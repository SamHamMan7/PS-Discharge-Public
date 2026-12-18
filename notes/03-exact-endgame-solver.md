# 03 - An exact endgame evaluator for Champions doubles with proven bounds

*2026-12-17. Built on openVGCengine. This note is about the method and where it is feasible. We have no ladder or gate result for it yet, and others have already reported that solver play-overrides add little Elo.*

## 1. Interval expectiminimax: anytime proven bounds, never a point guess

Every state carries an interval [lo, hi] on P(win).

- Terminal states are exact. Unsearched states are [0, 1].
- At each decision point (a turn or a forced replacement) we solve two matrix games exactly: one on the lower bounds and one on the upper bounds.
- A matrix game's value is monotone in its entries, so [value(lo game), value(hi game)] is a **proven bound** however much is still unexplored.
- When the budget runs out the solver reports bounds such as "P(win) in [0.667, 1]". It calls a result exact only when lo = hi.
- Refinement next opens the cell that can move a bound the most (gap times strategy weight). It uses iterative deepening and a transposition table.

**Lazy double oracle over the bound pair.** A cell is expanded only when it is needed: either the rows of either game's row strategy meet every column, or every row meets the columns of either game's column strategy. Once those cells are exact, the lower game already contains the upper game's maximin rows, so the bounds meet without opening the rest of the matrix. The lazy double oracle itself is known; running it across the lower/upper pair to prove the interval has converged is our twist. Wide doubles roots also get a lazy root and budget-aware chunked expansion.

Tests: 40 random matrix games checked with certificates, plus a 2 s budget that must return valid bounds. A guaranteed-win 1v1 fixture with 8x9 root joint actions solves exactly at 1.0 in 18 ms.

## 2. Make every engine draw enumerable, not just seedable

Stock openVGCengine can force random draws at only 11 named sites. Unsited draws could only be sampled: speed-tie shuffles, multi-hit counts, random targets, sleep and bind lengths, Protect streaks, ability procs.

We added a **sequence mode** to the engine's RNG. It records every draw of a turn step in order and can force the i-th draw to a given value. A cell of the matrix game is then enumerated exactly by depth-first search over the draw sequence:

1. Force a prefix of draws.
2. Split the first free draw into its outcome classes.
3. Treat each finished run as a leaf whose probability is the product of class sizes over bounds.

Outside sequence mode the engine is unchanged: same draws, same stream.

Census findings:

- We sorted every RNG call site in the engine into categories: damage roll, accuracy, crit, secondaries, status procs, Protect streaks, ability and item procs, durations, multi-hit counts, random targets and move pools, speed-tie ordering, and random base power.
- About 36 draws exist only to keep the stream in step with Showdown, and their values are discarded. We turned them into non-branching discards.
- One construct cannot be represented: a copied generator that looks ahead inside a step (Focus Band on a spread move). It is flagged as unsupported and raises an error instead of being guessed.

Check: one cell's exact win probability matched 2,000 seeded engine steps (within 4 sigma).

## 3. Lossless chance compression

Other solvers compress chance with lossy rules: median roll, a KO/no-KO split, crits only when they matter a lot. Ours is lossless.

- In sequence mode the damage calculation works out all 16 final damages and tags the draw with which rolls give equal damage. Rolls with equal final damage become one branch.
- Reached states are merged by a 128-bit hash of the whole state except the RNG and event history, with faint order canonicalised. A finished battle is keyed only by its winner, so all winning leaves collapse into one.
- An audit test on every fixture checks that the grouped enumeration equals the raw 16-way enumeration, and that the state-key partition matches the full state image.

## 4. Chance-line explanations

For the equilibrium rows against the opponent's equilibrium columns and best reply, the report groups chance outcomes by result. It drops draws that don't matter and merges sibling outcomes with the same result.

| Position (measured) | Result |
|---|---|
| Hand-written: 26 HP Charizard vs Rillaboom in grassy terrain | P(win) in [0.4792, 0.4857]. Losing lines: "Grassy Glide does not crit and rolls 93-100%" (p 0.479) and "crit" (p 0.042) |
| Hand-written: Protect stall | Exactly 1/27 (three Protects, each success 1/3 after the first), solved in 12.9 s |
| Ladder puzzle: 1v1, closed sheets, 4 sampled worlds, 20 s | P(we win) in [4.0%, 27.1%]. Our policy's own value said 5.9% |

## 5. A closed-form test suite

We built a set of constructed positions (11 cases, one of them over 9 thresholds) whose expected values were derived outside the solver:

- accuracy and base power from the move table, stats from the engine's stat calculation;
- the 16 damage rolls computed by hand with Showdown's formula;
- crit at 1/24, or the structure of the game itself.

The cases cover a sure win or loss, accuracy, damage-roll thresholds, priority in and out of range, speed ties, spread-move accuracy, Protect as matching pennies, weather and terrain. **All solve in milliseconds and match to 1e-9.** Examples:

- Damage-roll threshold = 1/24 + 23/24 x (KO rolls / 16), across 9 thresholds.
- Spread accuracy 2v1 = 1 - 0.95^2 = 0.0975, and the opponent's Nash strategy is the spread move.
- The Protect guess is 1/2, with both sides mixing 50/50.
- Psychic Terrain flips a priority loss from 0.0 to 1.0.

The full suite is 26 tests (16 for these positions and the solver's outputs, plus 10 engine-hook and solver tests) and takes about 35 s.

## 6. Where exact solving stops being feasible (measured)

Costs:

- Each enumerated leaf re-runs the turn. That takes about 8-13 us with recording, against about 2 us for a plain step.
- A 1v1 exchange needs about 40-200 runs per cell.
- Two attackers into one target with spread moves and secondaries need about **3,700 runs per cell**, and a 2v2 root has **5,760 cells**.
- HP values rarely coincide, so a 1v1 cell yields about 5-10 distinct non-terminal states and a doubles cell yields hundreds.

Real positions from our own lost games, 10 s each, 4 CPU threads:

| Mons left | Decisions | Exact | Informative bound (hi <= 0.6) | No information |
|---|---|---|---|---|
| 1v1 | 10 | 1 | 5 | 4 |
| 1v2 | 6 | 0 | 3 | 3 |
| 2v2 | 6 | 0 | 0 | 6 (root turn not enumerated in 10 s) |

Hand-written 2v1 and 2v2 positions stayed at [0.667, 1] and [0, 1] even at 60 s.

**Rule of thumb.**
- 1v1 is exact in milliseconds if the game ends within a turn, and in seconds to a minute if it ends within 3-4 turns.
- 2v1 and 2v2 are exact only when the current turn decides the game.

## 7. Where the solve time goes

About 70% of solve time is enumeration inside the engine; about 30% is the Python LPs and bookkeeping. A Rust rewrite of the solver could gain **at most about 1.4x**. The remaining levers are all in enumeration, ranked (these gains are projections, not measurements):

1. KO-aware damage grouping that merges every KO roll into one branch, checked by the same audit. It cuts runs per cell by up to about 16x per KO-ing hit.
2. Mid-turn memoisation, since identical intermediate states continue identically.
3. Alpha-beta windows on chance nodes for simultaneous moves, in the style of Star1/Star2.

## 8. Labels and play overrides are different jobs

- **Training labels:** produced only when the position is small enough and the solve closes exactly (gap 0). Otherwise there is no label, never a guess.
- **Closed sheets:** we solve each sampled world with full information and report the weighted mixture. That mixture is an **upper bound** on what a side that doesn't know the world can secure. It is not the imperfect-information value.
- **Play override:** off by default. It fires only when every world solves exactly within budget. When it declines, the stock search runs with its RNG state restored, so a declined decision is *identical* to stock play.

What it has changed in play so far: nothing. In a smoke run on one recorded open-sheet game with a 3 s budget, turns 1-3 were too large, and turn 4 (2v2) overran and restarted the worker. Turns 5-10 gave bounds only (from [0.04, 1] up to [0.963, 1]), so stock play ran every time and no decision broke.

Our older solver ran on the JS Showdown engine, was pessimistic, went 2 turns deep and used pure strategies only. It fired on 41 of 1,449 replayed decisions, and its 5 s budget stopped it on 82 more. That gives a sense of how rarely a sure-win checker can fire at all.

## What did not work / not done

- 2v2 roots are out of reach at 10-60 s.
- The Focus Band look-ahead construct is unsupported by design.
- The solver is not yet wired into our training teacher.

## Open questions

- How much does KO-aware grouping plus mid-turn memoisation actually move the 2v1 feasibility line?
- Is a world-mixture upper bound still useful as a training label if you also store the gap to a lower bound from a "worst world" solve?
