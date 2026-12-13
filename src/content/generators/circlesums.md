---
title: "Circle Sums"
blurb: "Circle Sums — place 1-9 so each corner circle sums its 2x2 block"
category: puzzle
version: "1.2.0"
---
Place 1 to 9 in the grid so that each circle equals the sum of the four
numbers around it.

## What it is

A 3×3 grid holds the digits 1 to 9, each once. A circle sits at each of the
four inner corners, and its number is the total of the 2×2 block of cells it
touches. A digit or two may be given. There is exactly one arrangement.

## How to play

The four circles overlap on the centre cell, and their sums add to a value
that pins it down. From there, corner cells belong to a single circle, so each
is forced by its circle's remaining total. Small, quick, and forgiving —
a good warm-up puzzle.

## Purpose

A compact number filler that rounds out the kids/family lane, with a mechanic
unlike any other in the catalogue: overlapping 2×2 block sums over a single
permutation of 1–9, rather than the no-repeat lines of `sudoku` or the cage
sums of `kakuro`.

## History

Puzzles of this kind — a 3×3 square of 1 to 9 with sums in circles at its
inner corners — were created for British newspapers in the 2010s and now run
daily in several papers; a cousin adds coloured cell groups.

## This implementation

- **Spec knobs:** `difficulty`, `cell`, `line`.
- **Generation:** a random permutation of 1–9 is placed, the four corner sums
  computed, and — if the sums alone are not enough — as few digits as possible
  revealed to force the answer, then trimmed.
- **Guarantees:** deterministic per seed; the digits are a permutation of 1–9
  and the four sums match (checked); and an exhaustive search over the
  permutations — pruning the moment a completed block misses its sum — proves
  exactly one arrangement fits. Rated by how many digits are given.
- **Version 1.1 — the request steers the board.** Version 1.0 ignored
  `difficulty` and served whatever the first permutation gave, almost
  always Easy (one or two digits given). Now Medium is a board whose four
  sums alone force the answer, found by trying up to 64 permutations; Kids
  shows extra digits on top of the minimal set until three are given; Easy
  keeps the first permutation where it rates Easy, so most Easy pages are
  unchanged (11 of 12 sampled). Rated, as before, by how many digits are given. Measured over
  seeds 1–20: Kids, Easy and Medium are served as asked (Medium on 18 seeds,
  Easy on the 2 whose 64 permutations all needed a digit). Hard and Expert
  do not exist on a 3×3 of sums: they are served as Medium (or Easy) and
  recorded with `requested_difficulty`.
