# 01 - Evaluation and gating: an anytime-valid A/B gate for search bots

*2026-12-17. Discharge, Champions VGC Reg M-D, openVGCengine.*

Everyone already knows the basics: play seat-swapped pairs, use common random numbers, screen and then confirm. This note covers what we do beyond that and what it costs. All simulation results use a trinomial pair model. "d" means the share of pairs that are decisive, so the pair score is non-zero; a 1-1 split scores 0. Our planning value is d = 0.37.

## 1. A betting e-process as the gate, not fixed-n screens or an SPRT

**Idea.** Each change is tested once, on a frozen panel of mirrored team-swap pairs. The gate looks at the data after every round and stops on its own. It runs two one-sided wealth processes. Each is a uniform mixture over five bet sizes, from 0.05 to 0.3.

- **Improvement process** (null: mean pair score <= 0). It returns ACCEPT when wealth reaches k/alpha, where k is a Bonferroni count of the candidates tested against the same baseline.
- **Futility process** (null: effect >= delta_min). It returns REJECT when wealth reaches 1/alpha.
- alpha = 0.01. There are two presets. *Screen* uses futility at +3 pp and a cap of 4,000 pooled pairs. *Ship* uses futility at +2 pp and a cap of 6,000.
- Hitting the cap returns INCONCLUSIVE. That run can be continued later to a larger cap and stay valid. We promote a change only on ACCEPT.

**Operating characteristics** (measured in simulation: 2,000 runs per cell, a check every 16 pairs):

| Preset | True effect | d | ACCEPT rate | Mean pairs to stop |
|---|---|---|---|---|
| screen | 0 (null) | 0.37 | 0.7% | 1,065 |
| screen | +2 pp | 0.37 | 79% | 1,930 |
| screen | +3 pp | 0.37 | 99.3% | 1,070 |
| screen | +5 pp | 0.37 | 100% | 427 |
| ship | +2 pp | 0.37 | 95% | ~2,390 |
| screen | +3 pp | 0.15 (targeted change) | 99.6% | 534 |
| screen, k = 3 | 0 (null) | 0.37 | 0.1% | - |
| screen, k = 3 | +3 pp | 0.37 | 99% | 1,320 |

**Compared with what we did before and with the alternatives** (same simulation):

- Our old practice was 128-pair screens judged by a 95% interval. That has a 99% interval of about +/-7 pp and roughly 11% power at +3 pp.
- A GSPRT used about 10% fewer pairs, but it depends on the variance model. With elo1 = +35 it failed a true +3 pp change 29% of the time.
- aGRAPA plug-in betting was worse than the mixture in every cell.

**Status.** The four-format ladder gate has no decisions in its ledger yet, so everything above is simulation. The same e-process did run the in-engine gates of our ExIt runs (note 05).

## 2. Mirrored pairs, not just paired ones

**Idea.** The two games of a team-swap pair share the battle seed and the per-seat policy seeds, and each team keeps its simulator side. Only the controller changes. So an A/A pair is deterministic, and a small change leaves most pairs exactly identical (score 0). If a change touches a share s of games, the number of pairs you need grows as 1/s rather than 1/s^2.

It also gives a cheap way to certify that a change leaves a format alone. Run 32-64 mirrored pairs and require at least 95% identical logs. This replaces a costly non-inferiority test.

**Measured A/A determinism (Dec 14):**

| Setting | Pairs | Identical logs (ignoring timestamps) |
|---|---|---|
| Both sides searching, OTS | 12 | 12 |
| Both sides searching, OTS Random | 12 | 10 |
| Both sides searching, CTS | 12 | 12 |
| Both sides searching, CTS Random | 12 | 11 |
| Raw policy, no search | 64 | 64 (all score 0) |

Two of the three diverging searched pairs changed the result, so 46 of 48 scored 0. Search fallbacks were identical on both sides (22 each). Team-swap pairing alone gives about 0.70x the variance of two independent games.

## 3. Format shopping: the one real hole, and the rule that closes it

**Problem.** Mirrored panel pairs are nearly deterministic, so re-testing a subset of formats on pairs you already played (for example after a pooled HOLD) replays the same games. If you choose those formats after seeing the results, you are selecting on the data. Our own method notes had recommended exactly this retest before we checked it.

**Rule.** The runner refuses a new run if the candidate and baseline configs (in either order) have already played overlapping pairs of the same panel. A follow-up must start on fresh panel pairs. One exception is allowed: continuing the same question past a futility stop under the stricter preset. That replays the same wealth path, which Ville's inequality still covers.

**Adversarial simulation** (10,000 runs per scenario, 4,000 for the last two; 4 formats, per-round checks, cap 4,000):

| Scenario (all are global nulls unless stated) | Error rate |
|---|---|
| Pooled test only, d 0.37: false ACCEPT | 0.57% |
| Pooled test, then 4 single-format retests on the same pairs, d 0.37: false ACCEPT | **2.83%** |
| Same, d 0.15: false ACCEPT, pooled only -> with retests | 0.13% -> **0.78%** |
| Opposite per-format effects (+4, +4, -4, -4 pp), with format guard: false ACCEPT | 0.27% (0.57% without the guard) |
| One format +15 pp, three at -5 pp (d 0.6): false ACCEPT | 0.10% |
| Worst-case null, d = 1: false ACCEPT | 0.52% |
| True effect exactly at the +3 pp futility boundary (d 0.15 to 1): false REJECT | 0.26-0.77% |
| The 99% confidence sequence ever excludes the true effect | 0.40-0.65% |

Section 2's A/A check shows why: replaying the same pairs reproduces almost every game.

## 4. A per-format guard on pooled ACCEPTs, and what it costs

**Rule.** We gate four ladder formats pooled: OTS, OTS Random, CTS and CTS Random. A pooled ACCEPT becomes HOLD if any format's point estimate is below -1 pp, or if its fixed-n 99% upper bound is below +0.5 pp. The guard can block a promotion but never cause one.

**Measured cost** (simulation, 2,000 runs per row, d 0.37, rounds of 4 pairs per format):

| True per-format effects (pp) | ACCEPT | HOLD |
|---|---|---|
| +3, +3, +3, +3 | 97.1% | 2.4% |
| +5, +5, +5, +5 | 97.3% | 2.6% |
| +6, +6, 0, 0 | - | 41% (1.5% with only the upper-bound rule; 12% if the floor applies only after 400 pairs) |
| +6, +6, +3, -3 | - | 77% |
| +8, +8, +2, -6 | - | 94% |

Almost all the false HOLDs come from the -1 pp floor, hit on a format that has only 100-200 pairs at an early stop. A format with true effect 0 and about 250 pairs has a standard error of about 1.9 pp. So we treat a HOLD as weak evidence of a regression and follow it up on fresh pairs. A change whose code path never touches a format scores exactly 0 there because of mirroring, so it can never trip the guard.

## 5. Feeding order: balanced rounds, prefix-stable panels

- Each panel is one fixed, hashed draw of 6,000 mirrored pairs. It is prefix-stable, so pair n is the same in every experiment.
- Each format counts only its contiguous completed prefix of pairs (the community already warns against counting games in finishing order).
- A round holds the same number of pairs from every format. It is fed to the gate only when all formats have finished it. Games still running at the stop are recorded but ignored.
- Pairs in one round are independent across formats. So the round's expected wealth factor stays <= 1 under the pooled null even when formats differ, which keeps the process a supermartingale under per-round checks. The heterogeneous-null rows above (0.10-0.27%) are consistent with this.
- A resumed run replays the same rounds and reaches the same checks and verdict. A unit test confirms that live and replayed runs match.
- Random-roster panels draw from a frozen pool of 768 rosters. At the 4k cap each roster is used about 2.6 times per format. A permutation test found no detectable team effect on the pair score.

## 6. What a valid gate costs on CPU search bots

Measured Dec 14 on a four-format A/A, 4 workers, machine about 60% loaded:

| Quantity | Searched (48 pairs) | Raw policy (64 pairs) |
|---|---|---|
| Wall clock | 442 s | 63 s |
| Worker-seconds per pair (with start-up) | 37 (about 30-32 at steady state) | 4.0 |

Decision time per game with search: OTS 16.0 s, OTS Random 13.8 s, CTS 11.6 s, CTS Random 15.0 s. With one worker per format the slowest format sets the pace, so budget about 32 s per pair, not the 29 s average.

- **Raw screens are only about 8x cheaper than searched ones, not the 25x we had assumed.** Search can also absorb raw gains, so a raw screen is only a pre-screen.
- Planning numbers at 4 workers: about 12k pairs per day. A null screen (about 1.07k pairs) takes about 2.2 h, a +5 pp change about 50 min, and the 4k cap about 8 h.
- On a GPU with batched in-engine games (256 pairs per batch), a raw-vs-raw gate ran at 52-62 games/s on a shared consumer card.

## 7. Harness pitfall: asymmetric timing instrumentation

In our match harness the candidate's ms-per-decision was its search process's own compute time. The baseline's was wall time around the whole agent call. In an A/A run with the same policy on both sides, the baseline read **5-15% slower** (measured, same 48-pair run). If you normalise by time or claim a speed win, check that both sides are timed the same way.

## 8. Variance reduction: measure before deploying

| Technique | Result | Decision |
|---|---|---|
| Hand-built luck control variates (crit, accuracy, secondaries, flinch, full paralysis, thaw and confusion residuals, signed toward the candidate) | About 5% lower pair variance pooled (-18% to +12% per run; game-level R^2 4%) | Not deployed |
| AIVAT with a frozen reference value net, as an informational side estimator | 4,096-pair A/A: mean shift -0.0002 +/- 0.0033 (no detectable bias); rho^2 = 0.17 | Informational only; it would need about 0.83x the pairs, not the 0.7x we had planned on |

Two control variates we ruled out on theory:

- A **turn-1 value** is not a valid control variate, because it depends on the candidate's own preview and lead.
- A **team-matchup prior** cancels inside a team-swap pair.

Our rho^2 of 0.17 is below the 20-30% others have reported for value-net AIVAT, measured here on Reg M-D doubles.

## 9. Price an information leak rather than assume it

Our input audit compared observations across the arena, the gate and the search scratch space, checked the battle history the net sees in training against what our live client builds, and counted how often hidden information reaches search. History matched on 550 of 550 frames. The audit found that the search teacher's "hidden" mode still showed the opponent's brought-but-unrevealed bench to search. Bring leaks are a known bug class; what we add here is what one was worth.

| Measure | Value |
|---|---|
| Searched roots with an unrevealed foe bench | 71.5% |
| ...of which leaves revealed a hidden mon | 21.6% |
| Teacher search vs raw policy, with the leak (400 OTS pairs) | +17.0 pp (95% CI +14.1 to +19.9) |
| Same, leak-free (foe's bring sampled from the preview head) | +15.25 pp (95% CI +12.4 to +18.1) |

The leak was worth about 1.75 pp, within noise. The leak-free arm runs at half the speed.

## 10. Check rules parity before trusting a search engine's look-ahead

We replayed 2,300 scenarios step by step, using the reference simulator's recorded dice, and compared the search engine against the simulator the games are played in. Scenario sets targeted each recent balance change. We then patched the engine's rules behind a format switch.

| Scenario set | Shipped engine | Patched engine |
|---|---|---|
| General (after fixing the harness) | 1000/1000 (652/1000 before the harness fix) | - |
| Commander | 123/300 | 299/300 |
| Flash Fire | 226/300 | 300/300 |
| Toxic Boost | 69/200 | 200/200 |
| Special Order | 18/200 | 200/200 |
| Priority blockers | 300/300 | 300/300 |
| **Targeted sets total** | **1,736/2,300 (75.5%)** | **2,299/2,300 (99.96%)** |

The parity harness needed its own fix first: a new mod-level random-target function made its dice trace desync. The one remaining miss is a dice-bookkeeping desync, not a rules difference.

## What did not work

- Fixed-n 128-pair screens: about 11% power at +3 pp.
- GSPRT: fragile to the variance model (29% failure on a true +3 pp at elo1 = +35).
- aGRAPA betting: worse in every cell.
- Event-level luck control variates: about 5% variance cut.
- Retesting single formats on pairs already played: false ACCEPT 0.57% -> 2.83%.

## Open questions

- The four-format ladder gate has not made a decision yet. Do the real d and the real stop times match the simulation?
- Can the -1 pp floor be made sample-size aware without letting real per-format regressions through? Applying it only after 400 pairs cut the (+6, +6, 0, 0) HOLD rate from 41% to 12%.
- Would AIVAT with a stronger or ensembled reference net get above rho^2 = 0.17 on doubles?
