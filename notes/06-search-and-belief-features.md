# 06 - Search and belief features on top of openVGCengine's search, including the null results

*2026-12-17. Reg M-D. "Changed the action in X%" always means against a stock search run from the same RNG state. Smoke-run W-L records are not strength evidence and are not reported as such.*

## 1. Choose the reply-prior mixture by held-out likelihood, not by games

The opponent reply panel is drawn from a 3-way mixture:

- the stock reply model,
- our own policy net evaluated from the opponent's seat,
- a reply model fine-tuned on the decisions of top-rated bots in public vgc.bot Reg M-D logs (pooled, not per bot).

We fitted the weights on a simplex grid (step 0.05) against opponents' actual joint actions. Those actions were reconstructed from public logs of our own ladder games: 5,506 opponent turn decisions from 1,000 games (500 own-team, 500 Random, from Dec 2), split by game hash into 2,854 tune and 2,652 test. None of these games were in the elite model's training selection.

| Reply prior | Test log-likelihood per decision |
|---|---|
| Stock reply model | -2.658 |
| Elite-fine-tuned reply model alone | -2.564 |
| Best mix without own net (0.35 / 0 / 0.65) | -2.523 |
| **Best mix: 0.3 stock / 0.1 own net / 0.6 elite** | **-2.482** |

- The gain over stock is +0.17 nats per decision: +0.15 on own-team, +0.20 on Random.
- Most of it comes from the elite model itself. The blend adds +0.082 over that model, and the own-net share adds about 0.04.
- **Time-ordered check.** Tuning on 496 earlier games and testing on 495 later ones chose exactly 0.3/0.1/0.6 again: +0.156 over stock, +0.076 over the elite model alone.

## 2. A 50/50 own-net + reply-model prior is *worse* than the reply model alone

Our own net is a sharp but brittle predictor of opponents. On average it gives the actual action *more* probability than the reply model does (0.236 vs 0.188). But it puts almost zero mass on some human-style actions.

| Prior (same 2,652 test decisions) | Log-likelihood | Panel coverage |
|---|---|---|
| Own net alone | -7.65 | 0.475 |
| Stock reply model | -2.658 | 0.716 |
| 50/50 own net + reply model | -2.735 | 0.719 |
| 2-way optimum (85% reply / 15% own) | -2.587 | - |

Panel coverage is computed exactly as search builds its 7-column reply panel. The own net helps only as a 10-15% component.

**Cost and effect of the mixture prior** (smoke runs of 16, 16 and 8 games):

- It changed the chosen action in 14-15% of searched decisions (14/97, 13/86, 7/48).
- It changed the reply panel in 65% (31/48).
- Overhead per decision was about 154-175 ms p50 and 172-192 ms p95, on a stock search of about 0.5-0.7 s p50.

## 3. Self-reply: a big gain on open sheets, none on closed

Self-reply means using the playing net as its own reply model, instead of the human-fit reply model that ships with 0.3.3.

| Comparison (vs 0.3.3 as released) | Result |
|---|---|
| 0.3.3 net + self-reply, OTS | **55.7%** (1,024 games, pair CI 52.7-58.6%, z 3.73) |
| 0.3.3 net + self-reply, CTS | 52.1% (CI 49.4-54.9%, z 1.54) |
| CTS-specialist PPO net, self-reply vs stock reply | 63.1% vs 63.6% (1,024 games each, same seeds). An earlier 128-pair screen had shown 67.6% vs 58.6%, which was noise. |

Community reports on this swap conflict: one found no gain (no sample size given), another a gain at play time on closed sheets. At 1,024 games per cell we see a clear split by sheet type: a gain on OTS and none on CTS.

## 4. Chance draws per payoff cell: an audit against 16 draws

Using several dice seeds per cell is common (others report 4-8). What we add is how often the pick actually changes.

On 53 OTS turns we kept candidates, replies and the pick draw fixed and varied only the chance draws:

| Common-random-number draws per cell | q-argmax agrees with the 16-draw reference |
|---|---|
| 1 (stock) | 67.9% |
| 4 | 84.9% |

- The 4-draw pick differed from the stock 1-draw pick in 13.2% of decisions.
- Cost: 4 draws took about 2.5x the stock search time (p50 0.57 s -> 1.4 s at 2 threads). 16 draws took 5.8 s p50 and 11.0 s p95.
- Under a 6 s per-decision budget capped at half the remaining search deadline, all 209 searched decisions in smoke runs got the full 4 draws (about 1.3 s per draw at p90 on 1 thread).
- No win-rate A/B was run for this feature alone.

## 5. Replace the stale set/spread prior instead of blending into it

Others have reported that a stale Reg M-C set library hurts a CTS bot. Our addition is a held-out measurement of the fix. Stock 0.3.0's closed-sheet prior is Reg M-C sets with no spreads, so every opponent world mon gets a 252/252 Adamant or Modest spread. We **replaced** it:

- Each opponent world is built from Reg M-D set counts, with sets that contradict revealed information down-weighted.
- Spreads come from exact M-D stat points, recovered by inverting our own random-ladder battle requests. The random pool comes from about 216k mon observations (8.9k distinct sets, 209 species).
- There is one prior for Random ladders and another for own-team ladders.

Held out by date: the prior was built from data up to Dec 10 and scored on 400 of our games from Dec 10-12 (100 per ladder). That covers 35,104 later-revealed moves and 8,788 later-revealed items.

| Metric, all ladders | Stock | M-D prior |
|---|---|---|
| Later-revealed moves present in world 0 | 0.725 | **0.837** |
| True set in top 3 | 0.704 | **0.899** |
| Later item correct | 0.495 | **0.820** |
| Ability correct | 0.816 | **0.954** |
| Nature correct (OTS) | 0.422 | **0.729** |
| Speed within final bounds | 0.818 | **0.911** |

Random ladders only (CTS Random / OTS Random): top-3 set 0.727 -> 0.896 and 0.631 -> 0.834; item 0.491 -> 0.561 and 0.461 -> 0.654.

**How often it changes play** (4 smoke runs of 16 games, about 100 searched decisions each):

- Closed sheets (Bo1): 31-34% of decisions (33/97, 30/98).
- Open sheets: 4-5% (5/99, 5/126), where only spread guesses change.
- A stock-vs-stock null check changed 0 of 10.
- Decision time stayed at about 0.5 s p50 and 1.0-1.1 s p95.

**Which ladder am I on?** The four Reg M-D ladders on vgc.bot send identical tier and rule lines, so the protocol does not say whether a game is Random or own-team. Our heuristic: if all six of our own sets are random-pool sets, it is Random; otherwise own-team. Correct on **399 of 400** held-out games (one Random game was read as own-team).

## 6. The whole stack against 0.3.3, and why we retired it

The stack combined the M-D prior, the mixture reply prior, 4-draw chance and one more belief feature that these notes do not cover.

| Comparison | Result |
|---|---|
| Old 0.3.0 net vs 0.3.3, without -> with the stack (128 pairs per mode, same seeds) | OTS 107/256 -> 136/256; CTS 128/256 -> 134/256 |
| 0.3.3 net + self-reply + stack vs 0.3.3, OTS | 54.9% (562/1024, z 3.1). No better than plain self-reply's 55.7%. |
| Same, CTS | **57.3% (587/1024)**, against 52.2% for self-reply alone |
| PPO net trained from 0.3.3 (no stack) vs the stack, OTS, same seeds | **625/1024 vs 562/1024 (+6.2 pts, paired z 3.0)** |

On a fresh net the feature gains mostly disappeared on OTS but held on CTS, and training beat the features. The stack was retired from the ladder.

## 7. Null results

| Idea | Result | Sample |
|---|---|---|
| Wider reply panel: 8x16 instead of 8x8, with self-reply | 137/256 OTS, 131/256 CTS, the same as 8x8, at twice the search time | 128 pairs per mode |
| Leaf values averaged over 0.3.3 plus our older 0.3.0-era checkpoint | 142/256 OTS, 128/256 CTS, against 137 and 131 for a single net with self-reply on the same seeds | 128 pairs per mode |
| OTS PPO net with leaf values averaged over itself, a later snapshot and 0.3.3 | 154/256, against 149/256 for the plain net on the same seeds | 128 pairs |

All within noise, none deployed. Others report about +3% for ensembles of *different-family* nets. With nets that share ancestry we saw no measurable gain at 128 pairs.

## Open questions

- Does the likelihood-optimal reply mix also maximise win rate, or does search want a more pessimistic prior than the true opponent distribution?
- Why does the belief stack still help on CTS with a fresh net but not on OTS? Our guess is that OTS gives the net the information the prior was supplying. We have not tested that.
