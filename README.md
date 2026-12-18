# Discharge: public notes

Discharge is a bot for Pokemon Champions VGC (Regulation M-D). It is built on openVGCengine and plays the vgc.bot ladders: OTS, OTS Random, CTS and CTS Random. This repo collects the ideas and measured results from our work that we have not seen elsewhere. Where the community already covers something, we skip it, unless we have our own measurement or a twist on it.

**These notes were written by Claude (an AI model) from our experiment logs, reports and commit history, and reviewed by the owner.** They contain ideas and measured results only. There is no bot code, no weights, no configs and no team pastes. Every number comes from our own runs and carries its sample size. Numbers labelled "simulation" are from simulation; everything else was measured. Notes are dated 2026-12-17.

## Notes

| # | Note | One-line summary |
|---|---|---|
| 01 | [Evaluation and gating](notes/01-evaluation-and-gating.md) | An anytime-valid betting e-process gate on mirrored team-swap pairs, a measured format-shopping hole and the rule that closes it, the cost of a per-format guard, real wall-clock cost on CPU search bots, and engine rules-parity checks. |
| 02 | [vgc.bot rating dynamics](notes/02-vgcbot-rating-dynamics.md) | From a ~110k-battle backtest: paired ladders (CTS Random included) move once per decided pair, the public API's seriesId field is not the rated unit, and nothing beat "no change" as a forecast. |
| 03 | [Exact endgame solver](notes/03-exact-endgame-solver.md) | Interval expectiminimax with proven anytime bounds, every engine draw made enumerable, lossless roll grouping, chance-line explanations, and a measured feasibility map by mons left. |
| 04 | [PPO fine-tuning on a small GPU](notes/04-ppo-fine-tuning-small-gpu.md) | The exploration-vs-anchor fixed point that unlearned a mature net, 0.3.3 vs 0.3.0 as a starting point, blind-spot reset starts from lost ladder games, and a FLOP and throughput profile on an RTX 3050 6 GB. |
| 05 | [Expert iteration](notes/05-expert-iteration.md) | Gate the tilted-sampling operator, not search argmax (+7.6 vs +17.0 pp); two gated ExIt runs went flat; the tilt flattens the student, which absorbs only 16-33% of the search signal. |
| 06 | [Search and belief features](notes/06-search-and-belief-features.md) | Reply-prior mixing fitted by held-out likelihood (50/50 own-net mixing is worse), self-reply split by sheet type, a Reg M-D belief prior with held-out coverage, and null results for wider search and ensembles. |
| 07 | [Bug classes](notes/07-bug-classes.md) | Specific bug shapes with rates: reconnect forme loss, cap-trimmed required candidates, Mega ability traps, roster-index reply mismatch, silent engine fallbacks, and encoder aliasing. |

## Headline numbers vs openVGCengine 0.3.3

These are simulator games against 0.3.3 as released, with search on both sides, in seat-swapped pairs on fixed seeds. They are not ladder ratings.

| Setup | OTS | CTS | Games per cell |
|---|---|---|---|
| Our PPO fine-tune from 0.3.3, OTS lineage (u100) + self-reply search | **61.0%** (625/1024) | - | 1,024 |
| Our PPO fine-tune from 0.3.3, CTS-only lineage (u500) | - | **63.6%** (651/1024) | 1,024 |
| 0.3.3 net + self-reply search (no training) | 55.7% | 52.2% | 1,024 |
| 0.3.3 net + self-reply + our search/belief stack (now retired) | 54.9% (562/1024) | 57.3% (587/1024) | 1,024 |
| Old 0.3.0 net (reference) | 41.8% (107/256) | 50.0% (128/256) | 256 |

Both trained lineages plateaued within a few hundred updates. Later checkpoints (OTS u300, CTS u800) were level with these. Community reports put 0.3.3 mid-ladder, so these numbers say where we stand against it, not against the top bots.

## Terms used in these notes

- **OTS / CTS**: open team sheets (Bo3 on vgc.bot) and closed team sheets (Bo1 on the own-team ladder). "Random" ladders hand both players generated teams.
- **0.3.0 / 0.3.3**: public releases of openVGCengine's network. 0.3.3 "as released" means its net, its human-fit reply model and its default one-turn search (8 of our candidate joint actions against 8 predicted opponent replies, leaves scored by the value net).
- **Search**: that one-turn search, unless a note says otherwise.
- **Reply model**: the model search uses to predict the opponent's joint action. **Self-reply** means using the playing net itself, evaluated from the opponent's seat, as the reply model instead of the shipped human-fit one.
- **uN** (u100, u500, ...): our checkpoint after N PPO updates of a fine-tuning run.
- **Pair**: two games on the same seed and teams with seats (or teams) swapped. **pp**: percentage points of score. **A/A**: a test of a setup against an identical copy of itself.
- **Stack**: a bundle of search and belief features we ran on the ladder before PPO fine-tuning replaced it (note 06).
- **ExIt**: expert iteration, training the policy toward search-improved targets (note 05).
