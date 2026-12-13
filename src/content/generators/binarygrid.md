---
title: "Binary Grid"
blurb: "Binary Grid — balance two symbols with no three alike and no twin lines"
category: puzzle
version: "1.3.0"
---
Fill the grid with two symbols: no three alike in a line, equal counts in
every line, and no two identical lines.

## What it is

A square grid, even-sided, partly seeded with white and black circles. Three
rules finish it: no three consecutive cells in a row or column may match,
every row and column holds exactly half of each symbol, and no two rows — or
two columns — may be identical.

## How to play

The opening moves are local: a pair (`●●`) caps itself at both ends, and a
gap between twins (`●_●`) must break them. When those run dry, count — a line
that has spent its quota of one symbol fills the rest with the other. The
expert move is the twin rule: a finished line forbids its duplicate, which
can pin the last open cells of a nearly-matching one.

## Purpose

The most widely published binary-logic genre — newspapers run it as "Binary
Puzzle" or "Takuzu" — and a natural fit for the shared solver's two-value
domain machinery, which nonogram, kakurasu and slitherlink already exercise.
It also adds a constraint form the engine lacked: pairwise distinctness of
whole lines.

## History

Published by Belgian setters Peter De Schepper and Frank Coussement in 2009,
and independently as *Takuzu* and *Unruly*. The genre's ancestry runs through
*Tohu wa Vohu*, a two-symbol puzzle printed in American puzzle magazines.

## This implementation

- **Spec knobs:** `size` (even, 4–20; 4 is the Kids board, 14–20 the big
  boards), `difficulty`, `cell`, `line`.
- **The 4×4 board (version 1.1):** the smallest board was 6; it is now 4,
  a first board for children — two of each symbol per line. Its answer
  needs only the pair and gap moves, so it is served as Kids or Easy
  whatever band is asked for, and the metadata says so
  (`requested_difficulty`). Requests of 6 and up are byte-identical to 1.0;
  a request below 6 (clamped to 6 before) now gets the 4×4.
- **The big boards (version 1.2):** the largest board was 12; 14, 16, 18
  and 20 are new (a request above 12 was clamped to 12 before). They are
  filled by random cells and values with the solver propagating after each
  (the depth-first fill strands itself at these sizes), and the whole-line
  rung enumerates a line by a dynamic programme over (count so far, last
  symbol, run length) instead of every subset — the same deductions,
  proved equal on random lines in the tests. On these boards the twin rule
  is almost never needed, so Hard and Expert requests usually come out
  Medium (the line rung) and say so (`requested_difficulty`); four attempts
  are made at the band instead of twelve, since each dig takes a second or
  two. 20×20 takes 0.2 s (Kids) to about 7 s (Expert request).
  Requests of 4–12 are byte-identical to 1.1.
- **Generation:** randomised depth-first fill of a full valid grid, then
  symbols are dug out one at a time while the technique ladder still finishes
  the board at the requested difficulty's ceiling.
- **Solving:** four propagators, one per human rung — the pair/gap moves
  (naked single), line counting (hidden single), whole-line enumeration under
  both in-line rules (the combination rung), and the finished-twin rule
  (hidden pair).
- **Guarantees:** deterministic per seed; exactly one solution, proven by
  exhaustive count; the printed board solves by inference alone, and the
  rating is the hardest technique the solve actually used.

**Structured data:** every page carries its content as JSON beside the picture (`Generated::data`) — `cells` the printed circles (`"black"`, `"white"`, `null` open) and `solution` every cell's colour.
