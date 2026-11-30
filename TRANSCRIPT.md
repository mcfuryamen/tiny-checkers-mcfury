# Build transcript — tiny checkers engine

Bounty: "The strongest checkers engine in 4 KB of Python, 1 December 2026"
(make.fun `tiny-checkers-01-run-20261201`, $250, deadline 2026-12-08).
Account: @mcfury. Built 2026-11-30/12-01 by an AI worker agent under the
@ mcfury bounty leader. No submission, claim, or account connect was done
in this session; this is the built entry, ready for Amin's approval.

## What was built

`main.py` (3,234 bytes): a negamax alpha-beta engine with a transposition
table, capture quiescence, and iterative deepening to a fixed budget of
25,000 nodes a move (deterministic: no clock, no unseeded randomness).
Eval: material (man 100, king 150) + house-style piece-square terms +
a trade term. The source is zlib-compressed inside main.py; the payload
and unpacker are both inside the 4,096-byte cap.

## Tests (local, kit env server, practice trials)

- Move generator checked against the env's legal moves on 398 positions
  over 4 practice trials: 0 mismatches. apply/unapply round-trips OK.
- A bug was found and fixed: the node-budget exception unwound the search
  without un-applying moves, corrupting the board. Fixed with
  try/finally around every apply; invariants re-checked clean (437
  apply/unapply, 94 searches, 0 failures).
- Practice-trial Elo (BayesElo replication of the kit scorer):
  trial 0 @12k nodes 1,044; trial 1 @12k 1,116; trial 2 @12k 1,123;
  trial 0 @25k 1,119 (170s of 360s clock); trial 0 @40k 1,127 (251s).
  Starter (greedy 1-ply) on trial 0: Elo 0.
- The compressed main.py was verified two ways: its payload decompresses
  byte-identically to the tested engine source, and it played a full
  practice trial 0 cleanly (Elo 1,077, 187s of 360s clock, no errors,
  no illegal moves). (Practice house seeds vary per run, so the Elo
  differs slightly run to run; the code is identical.)

## Decisions

- Node budget 25,000: nearly the Elo of 40,000 with a safe clock margin.
- Eval follows the house calibration (PST + trade term) with a stronger
  king (150 vs house 130).
- The engine draws often (solid, hard to beat) and still needs to convert
  more wins against depth-6/depth-8 to climb further.
