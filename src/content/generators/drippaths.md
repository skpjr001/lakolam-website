---
title: "Drip Paths"
blurb: "Drip Paths: place ledges, sponges and splitters so every cup gets its colour."
category: puzzle
version: "1.0.0"
---
Place the ledges, sponges and splitters so every cup catches its colour — and only its colour.

## What it is

Paint drips from spouts above a grid, one colour per spout, and falls
straight down. A cup waits under every column: each wants one colour, or
must stay empty. You are given a handful of tools to set on the empty
squares of the grid, and dark wall squares are already in place. There is
exactly one way to place the tools so that every cup comes out right. Every
colour carries its letter, so the page works in black ink and for
colour-blind solvers too.

## How to play

Paint falls straight down from each spout, one square at a time. When it
lands on a tool:

- a **left ledge** (an arrow pointing down to the left) moves the drip one
  column to the left, and it keeps falling from the square below;
- a **right ledge** moves it one column to the right;
- a **sponge** soaks the drip up: it goes no further;
- a **splitter** (a peak with two arrows) makes two drips, one falling a
  column to the left and one a column to the right.

A drip that falls onto a wall stops on top of it, and a drip pushed past
the side of the grid is lost. Drips never mix: two drips can pass through
the same square without changing each other.

At the bottom, a cup marked with a colour must catch that colour — one drip
or several, as long as nothing else falls in. A cup marked with a cross
must catch nothing at all. Place every tool shown under the grid, one per
square, on empty squares only. Draw the tools in, then trace each drip down
to check every cup.

Start with the cups that are hardest to reach: work out which spout can
get there and where it must turn. Walls are often the clue — a drip that
must get past a wall has only a few places it can step aside.

## Purpose

A path-tracing logic puzzle: it trains planning ahead and checking cause
and effect, since every tool changes everything below it. The small boards
suit young solvers learning to follow a rule step by step; the large ones
need real deduction about where each drip may turn, and the splitters make
one decision feed two paths.

## History

Falling-ball and marble-run toys — pegboards, chutes and switches that
send a ball one way or the other — are old favourites, and setting the
switches so that each ball ends in the right bin is a natural puzzle to
ask of them. Drip Paths borrows that idea and turns it into paint: it
belongs to a family of Lakolam drip games that share their colours, their
letters and their look of paint running down a wall.

## This implementation

- **Spec knobs:** `difficulty` (Kids: 2 ledges on a 5 × 4 grid with 2
  spouts; Easy: 3 tools — ledges and sponges — on 6 × 5; Medium: 4 tools on
  7 × 6 with 3 spouts; Hard: 5 on 8 × 7; Expert: 6 on 9 × 8; Medium up adds
  splitters); `style` `colour` (paint colours with letters) or `ink`
  (letters only); `cell` 20-60 pt (default 36); `line` 0.3-4 pt (default
  1.4). Out-of-range sizes are clamped and recorded as `requested_cell` /
  `requested_line`.
- **Generation:** spouts go over distinct columns with distinct pigments
  (Kids: primaries only), and a light scatter of walls is dealt below the
  first row. The stock is laid one tool at a time on a cell the paint
  already reaches, each on or below the row of the one before (so no tool
  is left dry by a later one), and the cups are read off where the paint
  lands; a deal where a cup gets two pigments, where fewer than two cups
  are filled (Medium up), or where the cups would already be right without
  tools is dropped. The solution counter then counts every placement of
  exactly that stock. While a second placement exists, a wall is put on a
  cell that the second placement uses and the first leaves dry (never just
  under a sponge of the first, which would make it pointless). Once the
  placement is unique, walls that the paint never touches are removed again,
  in a seeded order, wherever uniqueness survives — so the walls left are
  the ones the logic needs and the board does not give its paths away. Up to
  400 deals per band; the nearest band that can be made is served
  otherwise, with `requested_difficulty` (in practice every band is
  served).
- **Solving:** the counter goes down the board a row at a time. The paint
  arriving at a row is fixed by the rows above, so only a row's wet cells
  can change anything: each takes no tool or one from the stock. Dry empty
  cells are counted, and tools still in hand at the bottom go on dry cells
  — the ways to do that are counted exactly, so a spare tool that could sit
  anywhere is two solutions, not one. A position (row, paint per column,
  stock) shown to have no finish is remembered with its dry-cell count;
  cups whose pigment can no longer reach them and stocks that no longer fit
  prune early. The count stops at two, within a 400,000-node budget; a
  budget that runs out counts as ambiguous and the deal is dropped. Expert
  boards take a few thousand to a few tens of thousands of nodes.
- **Guarantees:** deterministic per seed; `unique: true` — exactly one
  placement of the stock makes every cup right; rated by `rating_basis:
  "tools"` (the number of tools, with the board that comes with each band);
  meta also gives `rows`, `cols`, `spouts`, `walls`, `stock` and
  `search_nodes` (the final proof). The answer is replayed by the rules
  written out afresh — each drip followed on its own from its spout —
  before the page is returned. Tests re-prove uniqueness by brute force
  over every placement of the stock (Kids to Medium), and check the counter
  against brute force on hundreds of random small boards.
- **Structured data:** `kind: "grid"` with `cells` (row-major, `"wall"`
  or null), `solution` (the tool on each cell: `"left"`, `"right"`,
  `"sponge"`, `"splitter"`, `"wall"`, or null), `spouts` and `cups` (one
  entry per column: a pigment name, or null for no spout / a cup that must
  stay empty) and `stock` (tools to place, by kind). A test rebuilds the
  board and answer from the data and replays it.
- **The app game:** `play` makes a board from a band and seed, places and
  removes tools with reasons for refusals, pours (where every drip went,
  segment by segment, for the animation), checks, lists legal moves, and
  hints: first a tool that is not part of the answer, then the next tool of
  the answer from the top (a step when paint already reaches its square,
  otherwise a reveal).
