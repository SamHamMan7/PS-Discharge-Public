# 05 - Expert iteration on openVGCengine: what we built, and why it went flat

*2026-12-17. Two gated ExIt runs, Dec 13-17. Both plateaued, so we stopped ExIt and put our effort into PPO fine-tuning from 0.3.3 (note 04). The tilted-label recipe itself, prior x exp(beta(q - mean q)) with mass preserved, is community knowledge. Below is what we added and measured.*

## 1. Gate the operator you actually distil, not the teacher's argmax

A mass-preserving tilted label can only move the policy as far as "sample from the tilted policy" beats "sample from the raw policy". That gap is much smaller than "argmax of search beats the raw net", which is what people usually quote as the teacher gap. We measured both before training and set a minimum for each: at least +5 pp for argmax-search and at least +1.5 pp for tilted sampling.

On the 0.3.0 net (400 seat-swapped open-sheet pairs per arm, common random numbers, same fixed slate):

| Operator vs raw policy | Gain (95% CI) |
|---|---|
| Argmax-q one-step search | +17.0 pp (+14.1 to +19.9) |
| **Sampling from the tilted label** | **+7.6 pp (+5.2 to +10.1)** |

So one generation can absorb **less than half** the headline teacher gap.

## 2. What went into the teacher and the loss

- **Coverage-scaled sharpness.** With the top-3 joint opponent replies, the reply set often covers well under the opponent head's mass, so q ignores Protect and switch replies and labels drift toward greedy attacks. Instead of adding every switch reply, we set per-row beta = 10 x min(1, coverage/0.6) on a q scale of [-1, 1], and give no label to rows whose covered mass is under 25%. In the 15-generation run, mean coverage was about 0.80 at generation 1 and about 0.76 by generation 15, and mean effective beta was about 9.4 against a nominal 10. About 90% of decisions were searched. With top-3 replies on this net, the guard rarely binds hard.
- **Per-row KL cap (design only, no separate A/B).** If KL(label || prior) over the candidates exceeds 1 nat, beta is lowered for that row until it fits. This stops a single bad leaf from pushing all the mass onto one move, for example a value-net "mirage" at a speed tie.
- **One soft CE on a stored sparse support.** At label time we store the generating snapshot's top joint actions covering at least 99.5% of mass (at most 64 entries, about 256 bytes per row). The target is the tilted label on the candidates and the snapshot's own probabilities elsewhere. Cross-entropy to that target equals KL(label || student) plus a constant. So the leash to the generating snapshot comes for free, and no snapshot nets have to stay on the GPU. Each row costs one encoder pass plus one second-slot head pass per distinct first-slot action. Tests confirm the loss has zero gradient when student = label, and that the log-prob matches the exact joint table to 1e-5.
- **A frozen value head on a shared trunk is not frozen.** Policy training moves the trunk, so the value drifts, and both teacher leaves and live search use that value. Our fix: score teacher leaves with a separate frozen copy of the start net, and add a value-anchor penalty of 0.5 x (v - v_start)^2 during the policy-only phase. (Found by reading the code before the build.)
- **Read the search options against the code.** In openVGCengine's one-step search, the "inject Protect" option adds *your own* Protect candidates (not opponent Protect replies) and raises k from 5 to 8. The "finish switch" option turns off duplicate-leaf dedupe. Together they cost about 2.7x the value rows per root (about 96 against about 32). Estimated teacher rate (projection): 110-150 roots/s for the benchmarked config against about 40-55 for the one as described.

## 3. A batched teacher on a shared 6 GB card

Search runs across 256 concurrent games in one batched engine pool.

- Forced and single-legal rows act raw.
- Every other root shares one batched candidate draw, one batched opponent-head call, and one step over 256 x 5 x 3 x 4 = 15,360 branch battles. Duplicate leaves are evaluated once.
- Generate, train, publish, telemetry and gate run one after another in one process, because a 6 GB card cannot hold separate processes for them.

| Throughput (RTX 3050 6 GB, shared, measured) | Value |
|---|---|
| Teacher search, end to end | 147 searched roots/s (155 search only) |
| With labels, 256 envs | 178 roots/s, 134.6 labels/s |
| Raw-vs-raw gate | 52-62 games/s, 256 pairs per batch |
| Long run, generation 2 onward | 124-147 labels/s (about 13-16 games/s) |
| Long run, generation 1 (GPU shared) | 63-78 labels/s |
| Total, run 1 | ~3.0M labels from ~324k games over 15 generations |

## 4. Stop rules: "two checks under +0.5" is mostly noise

We simulated our anytime-valid gate (note 01) and replaced that stop rule with a trend test.

- The trend test compares generation g with g-3 over 1,500 pairs. Training stops when its 95% upper bound is under +1 pp twice in a row and the anchor estimate has not risen over 3 generations.
- A per-generation screen uses futility at +2 pp. A long gate (futility at +1.5 pp, cap 10k pairs) makes the decisions.

Simulated with 1,000 runs per cell (600 for the long gate):

| Check | Result |
|---|---|
| Old rule, 600-pair checks (SD ~1.2 pp), every generation truly +0.5 pp | Fires falsely ~25% of the time |
| 3,000-pair screen, +3 pp | Passes 99% (median ~1.0k pairs) |
| 3,000-pair screen, +2 pp | Passes 69% |
| 3,000-pair screen, +1 pp | INCONCLUSIVE 77% |
| 3,000-pair screen, null | False pass 0.2% |
| Long gate, +1.5 pp | Passes 95% (median ~4k pairs) |
| Long gate, null | Fails 95% |

These assume that 63-68% of seat-swapped pairs are neutral under common random numbers, which we measured on our own pairs.

## 5. Results: a small real gain, then a plateau

**Run 1.** Started from the 0.3.0 net, with the 5x3 one-step teacher, tilted labels and the anchored loss. 15 generations of about 200k labels each.

| Generation | Gate | Result (measured) |
|---|---|---|
| 5 | Long gate, raw vs start net | **PASS, +1.1 pp** (6,400 pairs, 95% CI ~+0.5 to +1.7) |
| 5 | In-engine, search on | +0.6 pp (1,280 pairs, INCONCLUSIVE) |
| 6-14 | Per-generation screens | +0.55 to +1.12 pp (3,072 pairs each, all INCONCLUSIVE) |
| 9+ | Trend, g vs g-3 | ~0 or negative |
| 15 | Trend stop rule | Run ended |

A pooled out-of-family panel stayed positive every second generation, so there was no sign of overfitting to our own family. Our pre-run estimate for this budget had been +0.5 to +2 pp. The raw gain did not clearly survive search.

Value training on outcomes was switched on at generation 6. That confounds the later generations.

**Run 2: is a moving teacher the cause?** We froze the teacher (start net = anchor = teacher = 0.3.3), turned value training off, and raised the learning rate to 1e-4 with batch 4096 and a 1.5M-row buffer. The stop rule ended it after 5 generations. Gate points were -0.13, +0.13, -0.03, +0.54 and -0.13 pp. Label agreement stayed flat at about 0.896, so the labels kept teaching, but the net did not get stronger. A stationary teacher does not fix the plateau.

## 6. Why the tilt plateaus: it flattens the student

A tilt of the current snapshot toward search contains a generic part that looks the same even when q is pure noise. The student learns that generic part and only a fraction of the row-specific search signal.

**Absorption fit.** We regress the change in the snapshot's top-action mass on the label's change. The slope (alpha) is the row-specific share absorbed. The intercept (gamma) is a uniform pull away from the top action. We also flag "flattening" when policy margin falls while normalised entropy rises.

Measured over 15 generations:

- Labels built from noise q reproduce the flattening.
- The student absorbed only **16-33%** of the row-specific search signal.
- Entropy and anchor KL rose every generation.
- Label agreement (argmax raw = argmax label) drifted from 0.89 to 0.80, on about 200k rows per generation.
- No label-frame bug was found.

## 7. A gain on a reused roster bank that did not replicate

This is from Nov 23, on our previous engine: a guarded PPO continuation of an earlier ExIt pilot net. Measured against its origin with greedy play on a 96-roster-pair bank we had used before, round 1 scored **53.15% OTS** (roster-grouped 95% CI 51.18-55.12) and 52.22% CTS. On a fresh, disjoint bank of 60 roster pairs it scored **50.40% OTS / 48.83% CTS**, and round 2 scored 50.00% / 51.84% there. Each comparison scheduled 1,536 games. The OTS gain of about +3 pp shrank to about +0.4 pp. Final confirmation needs rosters no earlier test has touched.

## 8. What did not work

**Teacher variants.** We compared each against the base teacher head to head as argmax-search, at equal slates, 400 open-sheet pairs per arm. The figures come from our gate logs.

| Arm vs base teacher (400 OTS pairs each) | Gain (95% CI) |
|---|---|
| One Gumbel candidate from ranks 6-16 | +1.9 pp (-0.5 to +4.3) |
| 50/50 blend of own net (from the foe's seat) and opponent head for replies; this arm can read the foe's hidden bench | +0.9 (-1.6 to +3.4) |
| Foe Protect/switch reply columns | +0.1 (-2.2 to +2.4) |
| Prior-ranked replies | -1.25 (-3.6 to +1.1) |

All were INCONCLUSIVE, so we kept the base teacher. Others have reported large gains for prior-ranked shortlists and forced switch replies in other engines. We found none outside noise on openVGCengine.

Also:

- Pure ExIt from a strong PPO net: +1.1 pp, then flat (section 5).
- A stationary teacher: flat (section 5).

**Information-leak check.** The search teacher's hidden-information mode leaked the foe's unrevealed bench in 71.5% of searched roots. It was worth only about 1.75 pp of teacher gain (note 01, section 9). We also ran an A/A null check on the AIVAT estimator, on 4,096 pairs (note 01, section 8).

## Open questions

- Would a sharper operator, such as multi-step or Gumbel-style policy improvement with a proper improvement guarantee, absorb more than 16-33% of the search signal?
- Does ExIt look different from a net that is far from converged, or is the flattening term always there?
