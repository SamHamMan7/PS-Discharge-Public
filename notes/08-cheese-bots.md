# 08. Cheese bots: a scripted plan judged by a network

*Written with AI (Claude) from our own logs. Corrected December 26, 2026. The full version is [this gist](https://gist.github.com/SamHamMan7/4da65a802f018210e06125b0b36eb115).*

**The plan.** Audino sets Trick Room and uses Simple Beam on its own Overqwil, so every boost counts double. Overqwil stacks Stockpile, Minimize and Swords Dance. Malamar copies the boosts with Psych Up. Maushold, Grimmsnarl or Scovillain leads to protect Audino. The opening follows another author's setup bot, as seen in public ladder games.

**The design.** The script does not play. It lists joint actions that fit the plan, and they join the network's own candidates in a one-turn search. A value network picks the best.

**Results against the released openVGCengine 0.3.3, same games, 95% intervals:**

| Change | Sheets | New | Old | Difference |
|---|---|---:|---:|---:|
| Search decides instead of the script | open | 137/200 | 109/200 | +14.0 ±8.3 pp |
| The same | closed | 140/200 | 122/200 | +9.0 ±8.0 |
| No bonus for following the plan | open | 145/200 | 144/200 | +0.5 ±3.5 |
| Network trained for this team | open | 163/200 | 152/200 | +5.5 ±6.7 |
| Network trained for this team, own leads | closed | 160/200 | 140/200 | +10.0 ±7.4 |

**Live, December 20–26, all versions:** 3,387 of 5,075 on OTS (66.7%) and 2,210 of 3,622 on CTS (61.0%). Where the boosts were built and copied we won 86%; where they were never built, 5%.

**A guess can break a plan.** On closed sheets our set guess lacked one attack, so the search saw no use for the redirection move that protects the setup. With the right set, the same network and search chose it in 13 of 13 replayed games. The repair did not give a proven gain in wins (219 against 215 of 296).

**Prettier is not stronger.** Moves that achieve nothing fell from 6.0% to 0.6%. Wins over the same 100 games went from 79 to 83, which is within noise.

**Corrections.** An earlier version of this note named Clefable as the copier (it is Malamar) and described some repairs as larger than our tests showed.
