# 07 - Bug classes you probably share

*2026-12-17. These come from audits of Discharge: a Dec 16-17 bug hunt (4 independent finders plus an adversarial verify pass), an independent second-model code review whose findings we confirmed against the source, and earlier state-mechanics audits. Generic advice is left out ("check your leaks", "audit your encoder"). Each item is a specific bug shape, with a rate where we have one. Items already covered elsewhere are cross-referenced: the bring leak (note 01, section 9), the PPO fixed point and masking traps (note 04), and the seriesId grouping (note 02, section 3).*

## Live wrapper and deploy

| Bug | What happened | Measured |
|---|---|---|
| **Reconnect rebuilds a species-only team** | After a reconnect or a crashed search worker, our client-to-engine layer rebuilt the battle from a species-only sheet. Forme names were lost (Floette-Eternal, Indeedee-F, Arcanine-Hisui), the team no longer matched the engine's sets, and the bot played without the net for the rest of the game. Fix: rebind the existing tracker to the running battle. | 3 of 6 reconnects in one ladder run of one account |
| **Stale timers and no end-to-end deadline** | A crash timer left over from an earlier search fired later and threw away the next decision. Each stage had its own timeout, but nothing bounded their sum. Fix: one deadline per decision, and recycle the search worker after 2 timeouts. | Part of 9 confirmed bugs (8 fixed with regression tests) in the hunt |
| **Per-format config silently ignored** | A new config kept its old top-level kind, so the loader never read the per-ladder block. One account played the old net on every ladder overnight while the config file showed the new setup. Check the running processes' command lines after every deploy, not the config file. | 1 account, ~1 night |
| **Unsupported engine state means silent fallback** | openVGCengine rejects positions carrying the bad-poison counter volatile. Without our own toxic bookkeeping, those decisions skipped search and played the raw policy. Stock search failed on the same positions. | ~0.6% of live decisions; it caused all 4 search fallbacks in one 98-decision smoke run |
| **Revival Blessing sent as an ordinary replacement** | The caster's own request marks it "reviving" and expects a switch choice that picks a *fainted* teammate. A generic replacement adapter submitted a living bench Pokemon, and the choice was refused. | After the fix, replaying the failing seat revived the right Pokemon and finished 8 turns with zero invalid commands; 16 further sealed pairs had zero failed games |

## Search

- **The shortlist cap removes required candidates.** Search appended "must-evaluate" own moves (a switch, a Protect) to a capped candidate list. The trimming step could drop required moves that were already in the list to make room for the missing ones, so a move we had guaranteed was never evaluated. This is not the known "shortlist never contained Protect" problem: here the guarantee existed and the cap broke it. Fix: lock every required move first, then fill the remaining places from the ranked list. (No win-rate measurement.)
- **Stacked overrides cancel each other.** An engine-verified "wasted move" guard replaced a move that was certainly blocked or absorbed. A Follow Me redirect recheck then ran after it and re-chose the original wasted move. Run override passes in a fixed order and re-validate after the last one.
- **Multi-world search adds the wrong cells.** If each world sorts its opponent replies separately and you add cells by rank across worlds, column r in world 1 and column r in world 2 are different replies. Found by the second-model review in our trainer's search, where the default is one world, so it was harmless there; it breaks as soon as you add worlds.
- **Reply matcher indexes switches against the wrong roster order** (found Nov 23, on our previous engine). Public opponent requests list the active Pokemon first, while our oracle indexed switches by the public roster. The neural reply matcher also ignored switch destinations. As a result search simulated the wrong Pokemon switching in, for example an Indeedee-F switch evaluated as Garchomp. Measured: **15 of 39** shortlisted replies containing a switch, across 66 archived CTS decisions. Fix: match on base species under Species Clause, and keep move IDs, targets and Mega flags.
- From the second-model review, confirmed by reading the code: a forced switch at a search leaf always took the first bench option, and self-play team preview ignored the opponent's six.

## Belief and set inference

- **Inferred Scarf lost before the speed check.** Our M-D set prior inferred a Choice Scarf for an opponent, then dropped it when building the world used for turn-order prediction. Check that every inferred item reaches the speed calculation, not just the set label.
- **Mega Evolution breaks species-keyed set libraries** (found Nov 23, on our previous engine). A post-Mega No Guard was compared to the base forme's registered ability, so the set was discarded and the move pool collapsed. In 44 sealed rated turns replayed on the ladder engine, **15 moves the bot actually played had been missed** (7 absent from the legal pool, 8 pruned). The fix (match the Mega forme to its required stone, keep the current ability) restored all 5 affected moves, and 4 reached the final shortlist. The outside review flagged the same bug independently in our trainer's world sampler.
- **Champions-specific: Heatran's ability changes when it Mega Evolves.** Mega Heatran has Water Compaction, not Flash Fire: Fire is no longer absorbed, and Water hits raise its Defense. A belief model that carries the base ability across Mega Evolution gets both directions wrong. 307 of 2,823 Heatran games in our logs had Mega Heatran. The cost of the plain Flash Fire case, for scale: our Fire moves hit a Flash Fire Heatran 273 times in 221 games; 40 of those in losses were single-target, only 11 of the 40 came after Flash Fire had been revealed, and the engine confirmed 3 as certainly wasted (the rest were first hits while Flame Body was still possible).
- **Independent item sampling breaks Item Clause.** Worlds got duplicate items, and sets that need a rarer item vanished. Conditioning each draw on the items already assigned restored, for example, Pelipper's Ice Beam on a small diagnostic panel. The outside review found the same pattern in our trainer.

## Priority into Psychic Terrain: separate the bug from the misread

There are two classes:

1. A **wasted move**: terrain was already up when the bot decided. This is fixable like a legality bug.
2. A **misread**: Indeedee-F switches in that turn, and Psychic Surge resets terrain before our priority move resolves.

We check class 1 by replaying the turn in the Showdown engine over every public opposing build (up to 12, including unrevealed-ability alternatives), against attack and switch replies. A move is flagged only if it does nothing in every world.

| Measured on our M-D ladder logs | Value |
|---|---|
| Our moves blocked by Psychic Terrain | 175 in 164 games |
| ...with terrain already up / reset on switch-in | 81 / 94 |
| Loss positions with terrain up, confirmed wasted in every world with a better legal move available | 45 of 61 |
| Guard false-positive check | Fired 2 times in 399 random decisions from games against these teams, both real blocks |
| Guard latency | Median 0 ms, p95 ~200 ms |

## Preview rules

- **Rule-based preview overrides need locking.** Two bring rules fired in sequence, one for psychic-terrain teams and one for Heatran teams. The later rule benched a Pokemon the earlier one required, and in another version it benched our only Mega. Fix: any Pokemon a fired rule required or kept stays locked, and a required Pokemon never displaces a kept one.
- **OTS preview must bind Champions forme aliases**, so that a forme on the sheet matches the base species shown at preview.

## Training

- **Value head wrecked by imitation of lopsided games** (second-model review of our older VGC trainer). The imitation step trained the value head on outcomes of stomp games with no anchor (the anchor covered only the policy logits). Our logs had already shown the value head learned nothing (held-out loss 0.52).

## State encoding (from our earlier Gen 9 singles neural bot)

These were measured on our earlier singles bot, not the VGC net, but the shapes carry over to any client-side encoder.

- **Own request IDs vs public IDs.** Request IDs ("p1: Name") and public active IDs ("p1a: Name") differed, so public boosts never merged into our own Pokemon. On a deterministic 1,024-row prefix of our expert dataset, **0 of 1,024** rows had a nonzero own boost, while 645 had opponent boosts. A Pokemon that switched out also kept its active-only boosts and volatiles. Fix: canonicalise only the position letter, and clear active-only state on switches.
- **Unnamespaced role embeddings.** Event tokens summed from shared categorical embeddings with no per-role namespace cannot tell actor from target, or whose side a condition belongs to. Swapping actor and target, or own and opponent side conditions, gave effectively identical transformer states.
- **Short history windows fill with effect messages** (eight-event window). 973 of 1,024 rows had all 8 history slots full. Of 7,949 retained events, only 1,684 were moves and 959 switches, while damage and healing alone took 2,741. A synthetic test with different Protect histories produced identical tensors after 8 weather messages.
- **Reveal attribution.** For a "[from] item/ability ... [of] X" line, credit the reveal to X: a unique, already-revealed Pokemon, possibly on the bench. Do not credit the damaged target or whatever now holds X's old slot. Also gate the opponent's Tera type on a public Tera event, in case an upstream object carries the unrevealed type.

## Open questions

- Most of these were found by reading code, not by gate regressions. How many silent fallbacks like the toxic-counter one are still in the live path? Counting raw-policy fallbacks per cause on every deploy seems to be the cheapest detector.
