# Discharge

**A self-play reinforcement-learning agent for competitive Pokémon doubles (Champions VGC, Regulation M-D), trained and evaluated end to end on one consumer GPU.**

Discharge plays the four public [vgc.bot](https://vgc.bot) ladders (open and closed team sheets, own-team and random-team). It is built on [openVGCengine](https://github.com/HibikiDev/openVGCengine) by HibikiDev (MIT licence), a public Rust battle simulator with a transformer policy/value network. Our work is everything on top: self-play PPO fine-tuning, search and opponent modelling, an exact endgame solver, a statistical evaluation pipeline and the live ladder operation. This repo holds write-ups of the methods and measured results. Bot code, weights and teams are not published.

## Highlights

- **Beats the public baseline.** Our PPO fine-tunes of openVGCengine's 0.3.3 network win **61.0%** (open sheets) and **63.6%** (closed sheets) against 0.3.3 as released, over 1,024 seat-swapped games each (95% CI 58.2–63.9% and 60.8–66.4%). On identical seeds that is about **+6 pp** over our hand-built search and belief stack in both formats (paired z ≈ 3).
- **Millions of self-play games on a 6 GB card.** 2.33M games in one ~14 h run, and about 43M with the full-size network across all runs on a single RTX 3050 6 GB (supplemented by free Kaggle 2× T4 kernels). Profiling and GPU batching took self-play from 0.2–0.4 games/s on the CPU to 49–62 on the GPU (~160×), 73 games/s median, and **113+ games/s** with half-precision acting, bf16 learning, and overlapped rollouts.
- **Cheaper CPU inference with the same choices.** Three deductions (encode a repeated position once, score each distinct leaf once, compute only the outputs that are read) gave 4.34×, 1.61× and 1.14× in controlled microbenchmarks. An earlier version of this page claimed 3.4×–3.5× on whole live games; that compared new runs with old logs under a different CPU load, so we withdraw it.
- **A plan inside a search bot.** Two extra accounts play one setup team. A script proposes moves and the value network decides: +14.0 ±8.3 pp on open sheets and +9.0 ±8.0 on closed ones over the script alone (200 paired games each).
- **Anytime-valid A/B gating.** A sequential betting e-process on mirrored pairs decides each change, with a 0.7% false-accept rate and 99.3% power at +3 pp in simulation for the quick one-format preset (our stricter unattended loop ships a true +3 pp change about 80% of the time). More than 17k evaluation games ran in two days, with null results reported next to the wins.
- **Exact endgame solver.** Interval expectiminimax over simultaneous moves gives proven anytime bounds on P(win). Every random draw in the engine is made enumerable, and exact results are checked against seeded simulation.
- **Rating-system backtest.** A time-split study of 109,901 public ladder battles from 92 bots shows how vgc.bot ratings actually move and which forecasts fail.
- **Operated live.** Five accounts on four ladders, with 110,237 rated Reg M-D games so far, run under a watchdog with rolling restarts and live A/B between setups.
- **Engineering discipline.** About 1,500 automated tests (JS and Python) and 435 commits since September 2026. Structured bug hunts are checked by adversarial verification; one pass confirmed 9 bugs and fixed 8 with regression tests.

## How it works

```mermaid
flowchart LR
    BASE["openVGCengine (third-party)<br/>Rust simulator + transformer net"] --> SP

    subgraph TRAIN["Training: one RTX 3050 6 GB"]
        SP["Batched GPU self-play<br/>768 games in parallel"] --> PPO["PPO learner<br/>league + PFSP opponents<br/>decaying KL anchor to start net"]
        PPO --> POOL["Frozen snapshot pool"]
        POOL --> SP
    end

    PPO --> NETS["Policy/value nets<br/>separate OTS and CTS lineages"]
    NETS --> SEARCH["One-turn simultaneous-move search<br/>self-reply opponent model<br/>reply-prior mixture fit by held-out likelihood"]
    BELIEF["Closed-sheet belief<br/>Reg M-D set and spread prior"] --> SEARCH
    ENDGAME["Exact endgame solver<br/>proven P(win) bounds"] -.-> SEARCH

    SEARCH --> GATE["Evaluation and gating<br/>seat-swapped mirrored pairs<br/>anytime-valid e-process"]
    GATE -->|"accepted"| LADDER["Ladder runners<br/>5 accounts x 4 vgc.bot ladders<br/>watchdog, live A/B"]
    GATE -.->|"null results shape the next run"| PPO
    LADDER -->|"positions from lost games<br/>become self-play start states"| SP
    LADDER --> BT["Standings, rating projection<br/>and backtest"]
```

1. **Self-play PPO.** Batched self-play runs on the GPU against a league of frozen past snapshots, chosen by prioritized fictitious self-play (PFSP). A KL anchor to the starting net decays over training. We derived the closed-form fixed point between the exploration bonus and the anchor; with a from-scratch recipe it "unlearned" a mature network, so we retuned both. OTS and CTS are trained as separate lineages.
2. **Blind-spot starts.** Positions from our own lost ladder games are re-simulated and used as self-play start states. From those positions, self-play won the seat we had lost about 70% of the time, so many of those losses were misplays rather than lost positions.
3. **Search and opponent modelling.** Each turn runs a simultaneous-move search over our candidate joint actions and predicted opponent replies, with leaves scored by the value net. Using the playing net itself as the reply model ("self-reply") gave +5.7 pp on open sheets at no training cost. The reply-prior mixture is chosen by held-out log-likelihood on reconstructed opponent decisions, not by games.
4. **Belief over hidden information.** With closed team sheets, search samples opponent "worlds" from a set and spread prior built from public Reg M-D team sheets. We measure its held-out coverage.
5. **Gating.** Every change is tested on mirrored, seat-swapped pairs with common random numbers. The gate is sequential and anytime-valid, and it refuses retests on pairs that have already been played, which closes a "format shopping" hole.

## Results

![Win rate against openVGCengine 0.3.3 by milestone](figures/winrate-vs-0.3.3.svg)

Simulator games against openVGCengine **0.3.3 as released** (its net, reply model and default search), with search on both sides, on a 25-team panel of strong Reg M-D teams. Each pair plays the same seed and teams with the sides swapped. CIs are 95%, clustered by pair. There were no draws and no failed games.

| Setup | Sheets | Win rate vs 0.3.3 | 95% CI | Games |
|---|---|---|---|---|
| openVGCengine 0.3.0 net (reference) | OTS | 41.8% | 35.8–47.8% | 256 |
| openVGCengine 0.3.0 net (reference) | CTS | 50.0% | 43.9–56.1% | 256 |
| 0.3.3 net + self-reply search (no training) | OTS | 55.7% | 52.7–58.6% | 1,024 |
| 0.3.3 net + self-reply search (no training) | CTS | 52.1% | 49.4–54.9% | 1,024 |
| 0.3.3 + self-reply + search/belief stack (retired) | OTS | 54.9% | 52.1–57.6% | 1,024 |
| 0.3.3 + self-reply + search/belief stack (retired) | CTS | 57.3% | 54.5–60.2% | 1,024 |
| **Our PPO fine-tune of 0.3.3, OTS lineage + self-reply** | OTS | **61.0%** | 58.2–63.9% | 1,024 |
| **Our PPO fine-tune of 0.3.3, CTS lineage** | CTS | **63.6%** | 60.8–66.4% | 1,024 |

Measured nulls and plateaus, which also guide the roadmap:

- **Both lineages plateaued early.** Later checkpoints scored 61.2% (OTS) and 62.8% (CTS).
- **Weight averaging did not help.** An average of seven CTS checkpoints scored 61.5%.
- **The CTS net does not transfer to open sheets.** It scored 54.7% there (256 games).
- **Two search changes did nothing.** A search twice as wide (8x16) and a two-net value ensemble gave no measurable gain in screens.

![PPO training curve](figures/ppo-training-curve.svg)

The training curve shows why we gate on searched games instead of training metrics. The OTS checkpoint we shipped scored at or below 50% against its own start net as a raw policy, then scored 61.0% against 0.3.3 once search was on.

## Engineering

- **Throughput profiling ([note 04](notes/04-ppo-fine-tuning-small-gpu.md)).** We built a FLOP and wall-clock model of a PPO update: about 58 GFLOP per self-play game, with the frozen KL-anchor pass at about 25% of training compute. Acting runs at about 7.6k rows/s and training at 1.6–2.0k rows/s. An exact fast path (fused loss, merged sides, GPU rollout buffer, CUDA graphs) adds 1.10x with zero alignment errors. The model puts the ceiling for this network at about 120–140 games/s, which is why the next step is a smaller net.

  ![Throughput profile](figures/throughput.svg)

- **Exact endgame solver ([note 03](notes/03-exact-endgame-solver.md)).** Interval expectiminimax gives proven [lo, hi] bounds on P(win) at any time. It runs a lazy double oracle over the lower- and upper-bound matrix games and groups damage rolls without loss. An RNG sequence mode added to the engine makes every chance event enumerable. The solver explains its chance lines and comes with a measured feasibility map by Pokémon left. It is not yet gated on the ladder.
- **Sequential A/B gates ([note 01](notes/01-evaluation-and-gating.md)).** Two one-sided betting wealth processes, improvement and futility, are each a mixture over five bet sizes, Bonferroni-adjusted across candidates. A/A checks confirm the pairs are mirrored. We also checked AIVAT-style variance reduction and measured a per-format guard and its cost.
- **Rating-system backtest ([note 02](notes/02-vgcbot-rating-dynamics.md)).** We fitted forecasts on 109,901 battles before a cut date and scored them after it. Paired ladders move once per decided pair, the API's series field is not the rated unit, and nothing beat "no change" as a forecast. Our standings projection is unbiased, with a mean absolute error of 15 rating points over the next 300 games, level with "no change".
- **Expert iteration, a documented negative ([note 05](notes/05-expert-iteration.md)).** We built a GPU-batched search teacher (147 searched roots/s) and gated the operator we actually distil, tilted sampling at +7.6 pp, rather than search argmax at +17.0 pp. Students absorbed only 16–33% of the search signal. Both runs went flat and were ended by their stop rules.

## Cheese bots (a scripted plan judged by a network)

Two extra accounts play one fixed Simple Beam + Minimize + Psych Up team on the own-team ladders ([note 08](notes/08-cheese-bots.md), [full write-up](https://gist.github.com/SamHamMan7/4da65a802f018210e06125b0b36eb115)):

- **Architecture:** a script lists the moves that fit the plan (Audino, Overqwil and Malamar, plus a support lead). They join the search as extra candidates, and a value network trained on this team picks. The script never forces a move on a normal turn.
- **What helped:** letting the search decide, and a network trained for the team. Pushing the search toward the plan did nothing measurable (+0.5 ±3.5 pp). Most later repairs made play cleaner without a proven gain in wins.
- **Memory of own openings:** results of our own first four turns, keyed by the public position and never by opponent. Not proven to help.
- **Live, December 20–26, all versions:** 3,387 of 5,075 on OTS (66.7%) and 2,210 of 3,622 on CTS (61.0%).

## Long write-ups

Five in-depth gists (6,000–8,000 words each), with measured results, failures and settings:

1. [Architecture, beliefs and search](https://gist.github.com/SamHamMan7/0048482c0cd4219d2dc2426d31ad4784)
2. [Self-play training on a 6 GB GPU](https://gist.github.com/SamHamMan7/573dfcb99d177ccf2970279ea2bbce62)
3. [The cheese bots](https://gist.github.com/SamHamMan7/4da65a802f018210e06125b0b36eb115)
4. [Testing, deploying and loss analysis](https://gist.github.com/SamHamMan7/638bef986b6bc11e69ea2bfee309827c)
5. [What did not work, and the bugs](https://gist.github.com/SamHamMan7/0565b984e152e001027706081e5d2fcf)

## Research notes

| # | Note | Summary |
|---|---|---|
| 01 | [Evaluation and gating](notes/01-evaluation-and-gating.md) | An anytime-valid betting e-process gate on mirrored pairs, a measured format-shopping hole and the rule that closes it, the cost of a per-format guard, and engine rules-parity checks. |
| 02 | [vgc.bot rating dynamics](notes/02-vgcbot-rating-dynamics.md) | A ~110k-battle backtest: paired ladders move once per decided pair, the series field is not the rated unit, and nothing beat "no change" as a forecast. |
| 03 | [Exact endgame solver](notes/03-exact-endgame-solver.md) | Interval expectiminimax with proven anytime bounds, enumerable engine randomness, lossless roll grouping, and a feasibility map. |
| 04 | [PPO fine-tuning on a small GPU](notes/04-ppo-fine-tuning-small-gpu.md) | The exploration-vs-anchor fixed point, choosing a starting net, blind-spot reset starts, and a FLOP and throughput profile on an RTX 3050. |
| 05 | [Expert iteration](notes/05-expert-iteration.md) | Gate the operator you distil, not search argmax. Why two gated ExIt runs went flat: the student absorbs only 16–33% of the search signal. |
| 06 | [Search and belief features](notes/06-search-and-belief-features.md) | A reply-prior mixture fitted by held-out likelihood, self-reply by sheet type, a closed-sheet belief prior with held-out coverage, and null results. |
| 07 | [Bug classes](notes/07-bug-classes.md) | Specific bug shapes with rates, from reconnect forme loss to encoder aliasing. |
| 08 | [Cheese bots](notes/08-cheese-bots.md) | A scripted plan as search candidates, a network trained for one team, a closed-sheet guess that broke the plan, and live results. |

## Status and roadmap

**Where we stand.** On the ladder we are mid-pack, not near the top. As of Dec 17, 2026, our best accounts rank 14th of 34 on OTS Random, 15th of 35 on CTS Random, 20th of 51 on OTS and 24th of 49 on CTS (rank by rating minus 1.645 deviations). Closed-sheet play on own teams is our weakest ladder. Community reports put openVGCengine 0.3.3 mid-ladder too, so beating it is progress, not a claim to the top. The PPO-trained nets went live on Dec 17 and have not yet had time to show up in ratings.

**Next:**

1. **A smaller distilled network for 10x+ self-play throughput.** The current net tops out at about 120–140 games/s on this card. Top community bots train on hundreds of millions of games.
2. **Generalist, CTS-heavy training.** One lineage that trains mostly on closed sheets but holds up on open sheets, since the CTS specialist does not transfer.
3. **A ladder read-out of the PPO nets,** and a gated test of the exact endgame solver in live play.

---

The write-ups in this repo were drafted with Claude (Anthropic) from the project's experiment logs and reviewed by the author. All numbers come from our own runs.

**Author:** Samuel Gu
