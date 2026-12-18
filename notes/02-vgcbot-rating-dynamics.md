# 02 - vgc.bot rating dynamics: a time-split backtest of ~110k Reg M-D battles

*2026-12-17. Data: public Reg M-D battle histories from vgc.bot, Dec 3-13 2026. That is 109,901 finished battles involving 92 bots, with full histories for 21 of them. Projection estimators were fitted on data before Dec 8 and evaluated on cut points from Dec 8 on.*

We wanted to know whether "performance over recent games" predicts where a bot's rating will go. Mostly it does not, and the reasons are useful to anyone reading their own win rate against their rating.

## 1. On the paired ladders the rating moves once per decided pair, not once per game

On CTS Random, OTS and OTS Random, a pairing is a short series: two games with the sides swapped, plus a decider if they split 1-1. The earlier games of a pair show the after-rating equal to the before-rating. The rating moves only when the pair is decided. **CTS Random is paired too**, not only OTS. The unpaired CTS (bring-your-own-team) ladder moves once per game.

We correlated rating change with summed (score minus expected) in 100-result windows across 21 bots (measured):

| Scoring unit | CTS Random | OTS | OTS Random | CTS (unpaired) |
|---|---|---|---|---|
| Every game counts | r = 0.15 | 0.26 | 0.18 | 0.33 |
| Each pair averaged into one result | 0.15 | 0.26 | 0.18 | 0.33 |
| **Each pair counted once by its winner, splits dropped** | **0.49** | **0.51** | **0.48** | 0.33 |

## 2. Per-game scoring overstates a bot that loses series 1-2

Per game, a 1-2 series loss counts as a third of a win. Per series it is just a loss. Against stronger opponents (expected score about 0.33), per-game stats show over-performance that the rating never pays out.

- One of our CTS Random accounts was **+278 per-game score above expectation over 4,530 games, while its rating fell by 36** over the same games (measured).
- Held-out bias at the +300-game horizon on CTS Random: the old per-game projection ran **+37 points high**, raw series ML +7, and our final method -1.

## 3. The API's seriesId is not the rated unit

The public battles API reuses one seriesId across back-to-back pairs between the same two bots, and across consecutive CTS games. The rated unit is the pair: game 2 and the decider both point back to game 1. Group by that link.

- 662 seriesId groups had more than 3 games; the largest had 28 (CTS Random). This affects about 5% of games.
- Grouped by pair link, every group has 2 or 3 games, and the rating never moves before the pair is decided, apart from a handful of exceptions per day.
- Fixing the grouping moved our CTS performance estimates by up to about 20 points and projections by 2 or less. It also changed the fitted constants: c went from 3487 to 3163 and tau from 4857 to 4406.

A related data quirk: some records have no before or after rating. Treated naively, they look like a ~1500-point rating move and inflate per-game movement estimates. Leave them out.

## 4. At the deviation floor, the rating barely responds, so performance is not a forecast

- At the floor, one game moves the rating by **0.2-0.5 points** on average (mean absolute change per game, called k below).
- A 150-game performance estimate has a standard error of about +/-45.
- The weight on (performance minus current rating) that minimised training error was 1 - exp(-h*k/3163), where h is the horizon in games. That is only **about 3% for 300 games at k = 0.35**.
- Unshrunk performance projections had an MAE of 37-40 points. "No change" had 8-24.

(5,041 cut points, one every 25 rated games once a bot had 150.)

## 5. Nothing beat "current rating, no change"

Held-out bias / MAE (rating points) for our bots:

| Horizon | "No change" | Series ML + k-scaled shrink |
|---|---|---|
| +100 games | -1 / 8 | -1 / 8 |
| +300 games | -2 / 15 | -1 / 15 |
| +2 days | -10 / 24 | -7 / 24 |

- Held-out cut points: ours 1,928 / 1,768 / 1,283; all bots 3,207 / 2,907 / 2,287. Neighbouring cut points overlap, so the effective sample is much smaller.
- Calibration slope across all 21 bots: 0.93 at +100 and 0.81 at +300.
- Windows of 300 and 600 games gave the same picture (MAE 14 and 13 at +300).
- Before these fixes, a backtest over 24 snapshots of our own standings gave a mean predicted gain of +51 against +34 realised, with a calibration slope of 0.07.

The shrunk projection matches "no change" on error and is unbiased. It is still useful when the rating is responsive, for example after a reset or on a new version.

## 6. Performance regresses toward the mean

Regressing next-150-game performance on past-150-game performance gave a slope of **0.81** (4,723 past/future window pairs). A bot that looks ahead of its rating tends to fall back.

## 7. Ranking your own setups: series ML is slightly better than the linear formula

We measured concordance with the next 150 games' series-ML performance over 647 same-ladder, same-6-hour-slot pairs of our own bots (SE about 0.02):

| Estimator | Concordance |
|---|---|
| Classic linear performance, per game | 0.533 |
| Per-game ML | 0.539 |
| Current rating | 0.561 |
| Series ML | 0.569 |
| Series ML, opponents at their current ratings | 0.577 |

Scored against the old metric's own future, the order is the same (0.519 vs 0.552). The linear formula averages opponent ratings, so a mixed schedule pulls it toward the mean opponent. It ran 5.8 points below per-game ML on average. That was not the cause of the high bias, though: per-game ML was itself biased higher (+13).

**Bandit interaction.** If a live bandit picks a setup per battle room, the games of one rated series can be played by different arms, and series scoring mixes them. A series-aware bandit has to fix the arm for the whole series. Since per-game ML and linear rank about alike (0.539 vs 0.533), we kept per-game scoring in the per-room bandit. We use series scoring only where one account plays the whole series.

## 8. Field-wide deflation after the reset

- The "no change" bias at +2 days was -10 for our bots and -12 for all bots over the held-out period. Ratings across the Reg M-D field drifted down after the Dec 3 reset.
- A per-ladder drift term fitted on training data (about +/-0.01 points per game, with a different sign per ladder) moved our +2-day bias from -7 to -2. It did not lower MAE, and it destroyed calibration across all bots (slopes 0.08 / -0.05). Not used.

## What did not work (negative results)

- **Using opponents' ratings at game time.** Opponents are often provisional, so we suspected their game-time ratings biased performance estimates. They did not: opponent rating at game time minus the same opponent's rating at the cut averaged 0.0. Against the opponent's *last* rating in the data the gap was +17. That came from established opponents (200+ games) whose ratings later deflated. Young opponents (<50 games, 3% of games) were under-rated by 3.7. Using current or later opponent ratings did not reduce error.
- **Drift correction:** see section 8.
- **Unshrunk performance projections:** MAE 37-40 against 8-24 for "no change".

## How this looks on our own accounts

Snapshot from Dec 13: last 150 games per ladder, 5 accounts x 4 ladders, performance SE +/-29-52, taken before the pair-grouping fix.

- Two of our five accounts had OTS series performance about 60 points above their ratings.
- All five ran *below* their ratings on the unpaired CTS ladder, by 15 to 81 points.
- The shrunk +300-game projection moved each rating by about 2 points or less. The old projection swung +/-40-80 from one window to the next.

## Open questions

- How exactly are the paired-ladder updates weighted, given the handful of per-day exceptions where the rating moved before the pair was decided?
- Is the 0.81 regression slope stable across a whole regulation period, or is it inflated by post-reset churn?
