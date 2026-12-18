# 04 - Self-play PPO fine-tuning on openVGCengine, on a 6 GB consumer GPU

*2026-12-17. All "vs 0.3.3" numbers are games against openVGCengine 0.3.3 as released, with search on both sides, in seat-swapped pairs on fixed seeds. They are simulator results, not ladder ratings.*

## 1. Exploration bonus vs KL anchor: a closed-form fixed point that can unlearn your start net

Minimising e*KL(U||pi) + c*KL(pi_start||pi) has the fixed point

    pi = (c*pi_start + e*U) / (c + e)

so the policy mixes in a **uniform share of e/(e+c)**. The policy-gradient term is too small to hold it back. An exploration coefficient of 0.03, which comes from a from-scratch recipe, unlearned openVGCengine's 0.3.0 net (342M self-play games behind it) when we used it to fine-tune that net.

| Setting | Uniform share at the fixed point |
|---|---|
| explore 0.03, anchor 0.05 | 37.5% |
| explore 0.03, anchor at its old floor 0.005 | 86% |
| **Fix: explore 0.002, anchor floor 0.02** | about 4% at start, 9% at the floor |

What we saw (GPU run, 11 updates, 31.5k games):

- Entropy rose from 0.73 to 1.21 within 10 updates.
- KL to the start net reached 0.36 and kept rising.
- The raw policy's score against the start net fell from 47.6% at update 1 (632 games) to 41.7% at update 10 (696 games).
- On the start net, KL(U||pi) measured about 25-45 nats per row. A policy trained this long puts almost no mass on most legal actions.

**Rule of thumb:** keep the exploration coefficient well below the anchor coefficient, and lower it if entropy climbs steadily.

## 2. The starting checkpoint mattered more than the recipe

Similar PPO stalled when started from 0.3.0 and jumped when started from 0.3.3. Both lines plateaued within a few hundred updates.

| Run | Result (measured) |
|---|---|
| From 0.3.0, continuation to ~1.81M cumulative games | Training-time score vs 0.3.0 moved only from 51.95% to 53.33%. Raw head-to-heads against its own u562: u625 29/64 CTS, 33/64 OTS; u675 31/64 CTS, 27/64 OTS |
| From 0.3.0, CTS-only to u640 | 131/256 vs 0.3.0 on CTS (51.2%, pair-clustered CI 45.9-56.4%) |
| **From 0.3.3, OTS, u100, with self-reply search** | **625/1024 vs 0.3.3 (61.0%)** |
| **From 0.3.3, CTS-only, u500** | **651/1024 vs 0.3.3 (63.6%)** |
| Plateau check: OTS u300 | 627/1024, level with u100 |
| Plateau check: CTS u800 | 643/1024, against u500's 651 on the same seeds |
| Reference: old 0.3.0 net vs 0.3.3 | 107/256 OTS (41.8%), 128/256 CTS (50.0%). These are 128 pairs per mode. |

The 1,024-game results are 512 seat-swapped pairs each (a screen plus a confirmation).

## 3. Training-time league score predicted nothing

The OTS u100 checkpoint we deployed scored only **0.45-0.50 against its start net** in raw-policy training games. It looked flat. With search and self-reply it then scored 61.0% against 0.3.3. On the same seeds, our hand-built search and belief stack scored 562/1024, so the new net was **+6.2 points better (paired z 3.0)**; plain self-reply on the 0.3.3 net scored 570/1024 there (+5.4 points, paired z 2.6). If we had stopped on the training curve, we would have thrown it away.

## 4. Blind-spot reset starts built from our own lost ladder games

Restarting training from hard positions is a known idea in the community. What we add is how we picked the positions and a measurement of how winnable they still were.

- Each position is rebuilt inside the engine. Hidden information is sampled from the engine's own set belief: several set draws for closed sheets, usage-guessed spreads for open sheets.
- A turn is kept as a reset start if any of these holds:
  - the value moved by >= 0.5 with no chance event in between (excluded events: crit, miss, OHKO, full paralysis, freeze, confusion self-hit, non-Fake-Out flinch, Quick Claw, Focus Band, contact-ability rolls);
  - search disagreed with the raw policy;
  - a loss analysis flagged the turn.
- Both seats are then played by the live policy from that position.

Results (measured):

- 42 lost games, mostly against psychic-terrain and Heatran archetypes, produced **900 state-worlds** at about 13 s per game.
- From these positions, self-play **won the seat our ladder bot had lost about 70% of the time**: 68.6% of 274 games at update 1 and 70.2% of 332 games at update 2.
- So many of those positions were still winnable when our bot misplayed them. Both seats were played by the same policy, so this measures the positions, not the strength of the original opponents.

## 5. The opponent-action head on closed sheets: the measured gap

openVGCengine already trains its opponent-action head on open sheets only, and we kept that. The measured reason: the cross-entropy of the opponent-action auxiliary head was **4.3-4.7 on closed-sheet rows** against **0.78-1.05 on open-sheet rows** (measured on smoke runs and early updates, counted per update). On closed sheets the head cannot see unrevealed moves, so those rows are mostly noise.

## 6. The CTS net does not transfer to OTS

Others already run separate OTS and CTS nets. Our measurement: the CTS-only u500 net, played on OTS against 0.3.3, scored 140/256 (54.7%, 128 pairs), well below the OTS u100 net's 61.0% (1,024 games). Self-reply also splits by sheet type: it helped on OTS and did nothing for the CTS net (note 06, section 3).

## 7. Throughput: a per-FLOP budget on an RTX 3050 6 GB (PCIe x1)

The net is openVGCengine's d512/L4 (20.7M parameters). Per decision, it costs about 1,000 times as much as the simulator. **Learning costs more than acting.**

| Item (measured) | Value |
|---|---|
| FLOPs per self-play game | ~58 GFLOP: ~19 act rows x ~0.78 GFLOP plus ~13 learner rows x ~3.24 GFLOP |
| Frozen reference forward pass for the KL anchor | ~25% of training compute |
| Ceiling for full-data PPO on this card | ~120-140 games/s. Reaching 200 games/s needs a smaller net or less learner compute per game. |
| Act throughput | 7,649 rows/s at 256 rows per call |
| Train throughput | 1,571-1,982 rows/s |
| First GPU run | 49-62 games/s. A 52 s update split into network 11 s, engine + brings + Python 13 s, training 27 s. About 160x the CPU run's 0.22-0.43 games/s. |
| Exact fast path (fused loss, both sides in one forward pass, rollout buffer on the GPU, CUDA graphs) | 1.10x, with 0 row/GAE alignment errors |
| Later OTS run with the fast path, card to itself | ~74 games/s |
| Sharing the GPU with another training job | Halved: 28-32 games/s |
| Two PPO trainers on the 6 GB card | Memory overflow; one training step took 41 minutes |
| Engine threads, fully loaded CPU | 1 rayon thread 1,948 battles/s, 4 threads 319. At 1,024 envs, more threads stepped 3-5x faster. Load-dependent. |
| Grouping per-minibatch scalar-stat copies | Learner step 7.85 s -> 7.74 s (about 1.4%); not worth it |

## 8. Things that did not work

- **Checkpoint averaging (SWA).** We averaged the policy, preview and bring-value weights of 7 checkpoints (u300-u900) of the CTS run. It scored **630/1024 (61.5%)** against u500's **651/1024 (63.6%)** on the same seeds. Not deployed. This is a negative result for averaging a PPO fine-tune that had already plateaued at our learning rate.
- **Longer training past the early plateau:** see section 2.
- **The from-scratch exploration coefficient:** see section 1.

## 9. Methodology notes from our earlier singles PPO (Gen 9 Random Battles, not VGC)

These come from an earlier singles bot, but they transfer.

**Freeze the critic in *both* arms of a credit-assignment A/B.** The first draft of our GAE-vs-Monte-Carlo A/B froze the critic only in the MC arm. The GAE arm's value loss would still have moved the shared encoder and the global gradient norm, confounding the comparison. With both arms frozen (400 games / 13,367 decisions), the 200-game evaluations against a fixed heuristic were: source 69/200, GAE 76/200, MC 78/200. Paired transitions GAE -> MC were 69 win-win, 7 win-loss, 9 loss-win, 115 loss-loss: a net of +2, so no MC advantage. We audited the MC arm by perturbing value logits by +2 and checking that actor and encoder gradients changed by exactly 0.

**Report the paired transition matrix, not just aggregate win rates.** Source 37/100 against mirror-PPO 33/100 looks like a 4-game loss. In fact 14 of 100 games flipped (28 win-win, 9 win-loss, 5 loss-win, 58 loss-loss). In a 24-game sensitivity screen, the baseline, step 8 and step 16 all scored 7/24, while behaviour moved:

- voluntary switches went from 8.44% to 10.34%;
- move repetition went from 56.64% to 50.39%;
- value MSE went from 0.392 to 0.383;
- KL was 1.1e-4.

A mixed-opponent run (60 mirror plus 40 strong-heuristic games, 3,225 rows) scored 36/100.

**Silent PPO bugs a correctness audit found** (the reward, GAE and ratio formulas were already correct):

1. Finite masking sentinels plus large common logit offsets broke normalisation. Fix: use -inf for illegal actions, subtract the legal maximum, and guard 0 * -inf in KL and entropy. Adversarial test: illegal logits of 1e30 cannot absorb mass even when legal logits are -2e9.
2. Rollback after a rejected update restored weights and Adam but not the Python and Torch RNG states.
3. Duplicate or current-policy entries in the history league silently skewed the opponent mix.
4. Shape broadcasting, bad masks and NaN source outputs could get past some checks.

After the fixes, stored rollout log-probs matched the generating policy to about 3.3e-6 (signed values to 4.8e-6) on a 100-game / 3,442-row rollout. A crash at an epoch boundary now resumes to bitwise-identical CPU weights. These were correctness fixes; matched strength was 7/24 before and after.

## Open questions

- Why did 0.3.3 fine-tune so much better than 0.3.0? Is it representation quality, or just a better-calibrated value head for search?
- Can blind-spot reset starts move the plateau, or do they only speed up the climb to it?
- Is a smaller net plus more self-play games per second better than d512/L4 at about 70 games/s on this card?
