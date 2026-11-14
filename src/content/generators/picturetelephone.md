---
title: "Picture Telephone"
blurb: "Picture Telephone — fold-over chain sheets: draw the prompt, write what you see, draw that"
category: game
version: "1.0.0"
---
A word becomes a drawing, the drawing becomes words, the words become a new
drawing … and by the end nobody knows how a cat turned into a rocket.

## What it is

Fold-over chain sheets for 4 to 12 players, one sheet each. Every sheet
starts from a different printed prompt, then has a panel for every player:
draw, write, draw, write, all the way down. Each player only ever sees the
panel just before theirs, so the message drifts as it goes round. An
organiser's list names every sheet's starting prompt for the big reveal.

## How to play

Give everyone a sheet and a pencil. With 7 or more players, first cut each
sheet's two columns apart and tape the top of the second column under the
last panel of the first.

1. Read the prompt in panel 1 and draw it in panel 2. No letters or numbers.
2. Fold panel 1 under on its dashed line, so only your drawing shows, and
   pass the sheet to the next player.
3. Look only at the panel that shows. If it is a drawing, write what you
   think it is in the next panel; if it is words, draw them.
4. Fold the panel you looked at under, so only your own panel shows, and
   pass the sheet on again.

When every sheet is full, unfold them one at a time and read each chain
aloud, from the prompt to the last panel. The organiser's list says where
each one started.

## Purpose

A cooperative game where nobody can lose and the fun is in the mix-ups.
Drawing quickly and putting a picture into words are both good practice in
communicating, and the reveal at the end gets everyone laughing. No drawing
skill is needed — bad drawings make the best chains.

## History

The spoken game of telephone (or Chinese whispers), passing a whispered
message along a line, goes back at least to the 19th century. Drawing and
writing in turns on folded paper borrows from the Surrealists' "exquisite
corpse" of the 1920s, where each artist drew a part of a figure without
seeing the rest. The draw-then-describe chain is now a favourite party game
on paper and online.

## This implementation

- **Spec knobs:** `players` (4-12, default 6: one sheet each and one panel
  per player), `sheet` (1-12, clamped to `players`: which player's sheet),
  `audience` (`kids`: kid-safe prompts of tiers 1-2; `family`: kid-safe,
  every tier; `adults`: every prompt), `tier` (`mixed`, `1`, `2`, `3`; kids
  are served tier 2 for `3`), `fold_guides` (dashed fold lines with "fold
  panel N under" arrows and the numbered folding instructions, default on).
  Clamped values are reported as `requested_players`, `requested_sheet`,
  `requested_tier`.
- **Generation:** the word-bank entries the audience and tier allow are
  shuffled once by the seed, skipping any that shares an accepted name with
  an earlier one; sheet `k` takes prompt `k`, so a sheet keeps its prompt
  whatever the player count. Panels: panel 1 the prompt, then draw (tall,
  at least 110 pt) and write (a ruled line, at least 40 pt) in turn. Up to 6
  panels sit in one column; 7-12 in two columns, read down then across,
  with a dashed cut line between them and a "tape this edge under panel N"
  tab over the second.
- **Solving:** nothing to solve; the organiser's list (a hint page, not an
  answer key) names every sheet's prompt for the reveal.
- **Guarantees:** `distinct_prompts: true` — all `players` prompts of a set
  differ (no shared accepted name), kid-safe for kids and family;
  `layout_checked: true` — one panel per player numbered in reading order,
  kinds alternating, every panel inside the page's content box at its
  minimum height, no two overlapping, and (with fold guides) a fold line in
  the gap between every two panels of a column. Checked before drawing and
  re-checked from the structured data in tests. Meta also carries
  `panels`, `prompt`, `columns`, `kid_safe` and `rating_basis`.
- **Data:** `kind: "picturetelephone"` with `players`, `sheet`, `prompt`,
  every sheet's `prompts` (`key`, `source`, `answer`, `accepted`,
  `kid_safe`, `tier`), the `content` box, `panels` (`n`, `kind`, `column`,
  `rect` as `[x, y, w, h]` in points) and `folds` (`after`, `y`, `x0`,
  `x1`).
- **Credit:** prompts come from the shared word bank, which includes names
  of Quick, Draw! categories (Google, CC BY 4.0); the sheets print no
  doodles.
