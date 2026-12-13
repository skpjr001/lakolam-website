---
title: "Number Trail"
blurb: "Number Trail — number the path 1 to N, each touching the next, diagonals allowed"
category: puzzle
version: "1.1.0"
---
Fill in 1 to N so each number touches the next — across, down or diagonally.

## What it is

A grid, sometimes with a few cells blacked out, holding a scattering of
numbers. Fill every open cell so the numbers 1 to N form one unbroken path:
each number sits in one of the eight cells around the number before it. The
first and last numbers are circled and always printed. Some boards are
shaped — a heart, a diamond, a cross, or a big capital letter or digit — and
the path fills exactly the cells inside the outline.

## How to play

Count the steps. Two printed numbers five apart must be joined by a path of
five king moves, which confines every number between them to the cells within
reach of both. When a number has only one reachable cell, or a cell only one
number can reach, write it in. Harder boards need a sharper look: a number must
sit beside a possible home for the number before it *and* the number after it.
The hardest boards call for a short what-if — try a number in a cell and see
whether the chain still closes.

## Purpose

A syndicated newspaper puzzle, printed in daily papers in several countries,
and a close relative of the path-drawing games on phones. It complements
`numbricks`, whose path moves only orthogonally: allowing diagonals makes the
path tangle and cross itself, so the reasoning becomes step-counting over king
moves rather than parity and corridors.

## History

Invented by the Israeli mathematician Dr. Gyora Benedek and published from
2008 under a trademarked name drawn from the Hebrew word for riddle; the
genre is also printed under generic names as a number-path puzzle.

## This implementation

- **Spec knobs:** `width` and `height` (3–11; 0 picks a size from the
  difficulty), `holes` (knock about one cell in twelve out of the rectangle),
  `shape` (`rectangle`, the default; `heart`, `diamond`, `cross` — a
  silhouette on a 5–13 grid, by default Kids 7, Easy 8, Medium 9, Hard 10,
  Expert 11 cells a side; `holes` is ignored), `letter` (a capital A–Z or
  digit 0–9, lowercase accepted, the first such character of the text: the
  board is that glyph from a 5×7 bitmap at two cells per pixel, 10×14 cells,
  with the two cells beside every diagonal joint filled so each stroke is two
  cells wide; overrides `shape`, `width`, `height` and `holes`; text with no
  such character is refused), `difficulty`, `cell`, `line`.
- **Shaped boards:** the outline is fixed, so each attempt only lays a new
  path, from a tip of the shape (a cell with the fewest neighbours), by
  Warnsdorff's order with pruning — the unvisited cells must stay connected
  to the head and at most one may be a dead end. Cells outside the outline
  are left blank and the outline is drawn bold. Every A–Z and 0–9 builds.
  Bands are the rectangle's: Kids and Easy range, Medium chain, Hard trial;
  silhouettes stay under 70 numbers, so an Expert request is served Hard and
  labelled so (13-cell silhouettes would reach Expert, but digging them takes
  10–30 s). Letter boards hold 60–90 numbers. Generation takes under 1 s.
- **Generation:** a random Hamiltonian king-move path is laid through the open
  cells by Warnsdorff's rule with backtracking; every number starts printed,
  and numbers are erased (never 1 or N) while the solver still places them
  all by inference at or below the requested difficulty.
- **Solving:** a candidate set per number and a technique ladder — *range*
  (step counts from placed numbers, plus number and cell singles), *chain*
  (a number must neighbour a candidate of its predecessor and successor),
  *pair* (two numbers sharing the same two cells own them), and *trial*
  (place, propagate, strike the cell on a contradiction).
- **Guarantees:** deterministic per seed; exactly one path, since every
  deduction is sound and the ladder places every number — confirmed in the
  tests by exhaustive counts: a plain path walk on small boards, a pruned
  branching count on large ones. Rated by the hardest technique
  needed; trial boards of 70+ numbers rate Expert, smaller ones Hard. The
  answer key traces the path.
- **Structured data:** the page also carries the board as JSON (`kind:
  "grid"`, index `r * cols + c`): `blocked` cells (off the board), the
  printed numbers as `cells`/`givens`, and the full path as `solution` (each
  open cell's number, 1 to N, each touching the next, diagonals included;
  null on blocked cells).
