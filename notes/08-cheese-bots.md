# 08 — Cheese Bots: Hybrid Scripted + Neural Setup Pilots

Alongside our pure neural + search Discharge accounts, we operate two specialized **Cheese** accounts (`cheese` and `cheese2`) on the own-team `ots` and `cts` ladders of `vgc.bot`.

## Why hybrid instead of pure neural or pure script

A multi-turn Simple Beam + Minimize + Psych Up combo (`Audino`, `Overqwil`, `Clefable`, `Scovillain`, `Grimmsnarl`, `Maushold`) requires executing an exact 5–6 turn sequence (`Trick Room` → `Simple Beam` onto `Overqwil` → `Stockpile` / `Minimize` / `Swords Dance` + `Heal Pulse` → `Clefable` `Psych Up` + `Stored Power`). Pure RL agents rarely discover or maintain that precision without heavy reward shaping, while pure rule scripts collapse the moment an opponent disrupts the line (Fake Out + double-target KO, Taunt, Imprison, Roar, or early crits).

Our hybrid pilot asks the full neural + search base agent for every decision, applies deterministic combo rules only when the board is in a clean setup phase, and hands control seamlessly back to search whenever the setup is broken, a foe sets up first, or the game reaches an unscripted endgame.

## Forensic fixes that drove live gains

Every major jump in Cheese's rating came from replaying real ladder losses rather than guessing heuristics:

1. **Closed-sheet `Audino` survival (77 of 146 CTS losses):** One recurring Floette + Registeel six beat Cheese 11 `77/110` times on CTS (vs `346/415 = 83%` against everyone else). The closed-sheet prior guessed Floette lacked `Moonblast`, making `Rage Powder` look useless; `Scovillain` clicked `Leech Seed` on turn 1 (`108/110`, letting `Fake Out` flinch `Audino`) and `Overheat` on turn 2 (`Audino` fainted `77/77`). Weighting exact-six set matches flipped 13/13 replayed games to `Trick Room + Rage Powder`.
2. **Redirector interaction on ally moves:** `Follow Me` and `Rage Powder` redirect ally-targeted `Psych Up` and `Simple Beam` too. Replays caught 34 wasted `Psych Up` clicks into known redirectors (`0/34` succeeded).
3. **Critical-hit exposure & wasted turns:** Post-setup, we won `105/150` games when `Overqwil` or `Clefable` took a critical hit vs `463/495` without one. Guarding redundant post-setup clicks reduces free crit rolls.
4. **Adaptive lead selection & public-position opening memory (Cheese 18–19):** Tracks lead outcomes per opposing six and opening-line win rates across turns 1–4 keyed strictly by public board state (never by player name), nudging search away from lines that repeatedly lose into the same opposing six.

## Measured live performance (Dec 26, Cheese 19)

| Format | Record (since deploy) | Win rate | Notes |
|---|---:|---:|---|
| `ots` | 109–63 | **63%** | Reached **#3 (1709)** and **#6 (1692)** on the OTS ladder (`66–23` over the afternoon stretch) |
| `cts` | 75–65 | **54%** | Outperformed pre-19 expectation (`41.7%`) against matched opponents |
