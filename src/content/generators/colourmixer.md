---
title: "Colour Mixer"
blurb: "Colour Mixer: open the gates in the right order so the drips mix to the goal colours."
category: puzzle
version: "1.0.0"
---
Open the gates in the right order so the paint mixes into the goal colours.

## What it is

A row of columns, each with a drip of one primary paint at the top: red,
yellow or blue. Between every two neighbouring columns sits a gate, named
A, B, C and so on from the left. Along the bottom, a goal row shows the
colour each column must end up holding. Every drip and goal carries its
colour's letter, so the page works in black ink and for colour-blind
solvers too. Every puzzle has exactly one answer.

## How to play

Opening a gate lets the paint in its two columns run together, and then the
gate closes again. Both columns now hold the mixture:

- red and yellow make orange (O), red and blue make purple (P), yellow and
  blue make green (G);
- any colour with all three primaries in it is brown (N);
- paint mixed with the same colour stays that colour.

Each gate can be opened at most once, and paint can never be taken out
again: once a column holds a colour its goal does not have, that column is
spoiled. The order matters. If the columns hold red, yellow and blue,
opening A then B gives orange, brown, brown, but B then A gives brown,
brown, green.

Decide which gates to open and in what order so that every column ends with
its goal colour. Some gates stay shut. Write your answer as the gate letters
in the order you open them. Two gates that share no column can be opened in
either order: they give the same result.

Work backwards from the goal row. A column whose goal is still a primary
must never be touched by a gate that brings in another colour, and a
column that must stay orange can never meet blue.

## Purpose

A short logic puzzle about order and consequences, built on the paint
mixing children learn early. Small boards teach the secondary colours; big
ones need real planning, because mixing can't be undone and a gate opened
too early spoils the columns beside it.

## History

Colour mixing has long been a theme of children's activity pages and
classroom science. Puzzles where the order of irreversible moves matters
are older still, from switch-and-lamp puzzles to sequencing problems.
This puzzle joins the two: each move mixes two neighbours, and the goal
row shows only the end result.

## This implementation

- **Spec knobs:** `difficulty`; `columns` 3-8 (null = by band: Kids 3-4,
  Easy 4-5, Medium 5-6, Hard 6-7, Expert 7-8); `style` `colour` (paint
  colours with letters) or `ink` (letters only); `cell` (column spacing,
  24-120 pt) and `line` (0.3-4 pt). Out-of-range values are clamped and
  reported as `requested_columns`, `requested_cell` or `requested_line`.
- **Rules:** pigments are sets of primaries and mixing is their union
  (shared with the other drip games through `lako-drip`). Opening gate `g`
  sets columns `g` and `g + 1` to their mix; every gate opens at most once.
- **Generation:** a seeded row of primaries; then every sequence of
  distinct gates is enumerated (at most 13,700 for eight columns), recording
  each end state and the answers that reach it. Gates that share no column
  commute, so an answer is the set of gates opened plus, for each two
  neighbouring opened gates, which opens first. The goal is drawn from the
  end states exactly one answer reaches, preferring the band's number of
  gates; up to 12 goals are rated per row and up to 60 rows are tried. If
  no goal rates in the requested band (three columns cannot reach Expert),
  the nearest band found is served and `requested_difficulty` records the
  request.
- **Solving and rating:** the rating counts what a solve has to get past:
  `score = 2 × gates opened + tempting dead ends`, where a tempting dead end
  is a position (columns and gates used) reachable without spoiling any
  column from which the goal can no longer be reached. Bands: Kids up to 5,
  Easy 6-10, Medium 11-17, Hard 18-29, Expert 30 or more
  (`rating_basis: "score = 2 x gates opened + tempting dead ends"`). Meta
  also reports `gates_opened`, `order_constraints` (neighbouring opened
  pairs whose order is forced), `dead_ends` and `near_misses` (other
  answers that end with all but one column right).
- **Guarantees:** deterministic per seed; `unique: true` — exactly one
  answer reaches the goal, proved by exhaustive enumeration with no search
  budget, and re-checked before the page is returned. Tests re-prove
  uniqueness with an independent count (every ordering of every gate set,
  the mixing rule written out on primary bits, orders grouped by their
  lexicographic normal form) across all bands, and replay the answer
  (`obeys()`). The look of the drips (their wobble) comes from a separate
  random stream and never changes the puzzle.
- **Answer key:** the drips run down the columns, changing colour at each
  step; each opened gate is a numbered bridge between its columns. Below,
  the gates to open in order and the gates that stay shut.
- **Structured data:** `kind: "colourmixer"`, with `start` and `goal`
  (pigment names per column, left to right), `gates` (gate `g` joins
  columns `g` and `g + 1`, counted from 0, printed A, B, C …), `solution`
  (one tap order of gate indices), `shut` (gates left closed) and `before`
  (the neighbouring pairs whose order is forced, first gate first). Any tap
  order keeping the `before` pairs is the same answer.
