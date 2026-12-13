---
title: "Reverse Drip"
blurb: "Reverse Drip: work out where and in what order each drip fell to paint the picture."
category: puzzle
version: "1.0.0"
---
A finished drip painting and the drips that made it: work out where each one fell, and when.

## What it is

A wall of squares has been painted by letting drips of paint run down it.
Every drip was dropped at the top of a column, ran straight down for its
length, and splashed one square to each side where it stopped. Later drips
painted over earlier ones. You are shown the finished painting and the
cards for every drip used (its colour and its length), and you rebuild the
painting: each drip's column, and the order they fell.

## How to play

- Each card is one drip: a colour and a length. A drip of length 4 dropped
  in a column paints the top 4 squares of that column, then splashes onto
  the square to its left and the square to its right on the row where it
  stopped (only on the wall: a drip at the edge splashes one side).
- Paint covers paint. A drip dropped later hides whatever was under it.
- Every card was used exactly once, and squares left white were never
  touched by any drip.
- Write a column number and a drop number (1 for the first drip to fall)
  on every card so that dropping them in that order paints exactly the
  picture.
- Work backwards: the last drip to fall shows in every square it painted.
  Find one that fits, take it off in your head, and see what it uncovers.
- Each colour also has a letter (R red, Y yellow, B blue, O orange,
  P purple, G green, N brown), so the colours never have to be told apart
  by eye.
- Drips whose paint never meets can fall in either order: any order that
  repaints the picture is right.

## Purpose

Reverse Drip is a layering puzzle: reading a flat picture as a stack of
events and undoing it one layer at a time. It trains working backwards,
spotting what must have come last, and keeping several partial
explanations in mind — the same reasoning used to read overlapping
shapes, a stack of cards, or the order paint went on a wall.

## History

Puzzles about the order in which overlapping pieces were laid down are an
old family: stacked paper squares, piles of sticks, overlapping stamps and
tiles, where the reader must say which went first. Reverse Drip moves the
idea onto a dripping wall, where every drip has a fixed shape (a run and a
splash) given by one number, so the whole puzzle can be printed as a grid
and a row of cards. It was made for Lakolam in 2026, beside five other
games that share the same paint and drips.

## This implementation

**Spec knobs.** `difficulty` (Kids to Expert); `columns` 3-9 and `rows`
4-12 (null = chosen by the band: Kids 4 × 5, Easy 5 × 6, Medium 6 × 7, Hard
7 × 8, Expert 8 × 9); `drips` 2-12 (null = chosen by the band: Kids 3, Easy
4-5, Medium 6, Hard 7-8, Expert 9-10); `style` `colour` (paint colours with
letters) or `ink` (letters only, for black-and-white printing); `cell`
14-60 pt; `line` 0.3-4 pt. A value outside its range is moved into it and
reported in the metadata as `requested_<field>`. When a wall is too small
for the drips asked, no painting of that many drips has a single answer;
the generator then places fewer and reports `requested_drips`.

**Generation.** Drip cards are distinct (colour, length) pairs drawn from
the band's colours (Kids the three primaries, Easy six, Medium and up all
seven). They are dropped in a random order, each column chosen at random
or, two times in three, beside a drip already dropped, so paint overlaps.
A painting in which some drip is wholly covered is thrown away. The rest
are proven (below) and rated; the first painting proven unique in the
requested band is kept, else the nearest band any attempt reached (with
`requested_difficulty`). The trail shapes on the cards wobble from a
separate random stream that never touches the puzzle.

**Solving.** The answer is each drip's column and which drip's paint shows
in every square; two drop orders that agree on those are the same answer
(drips whose paint never meets may swap). The solver peels the painting
from the top: a drip can be the last one left only if every square it
paints is either already explained by a drip peeled before it or shows
its colour. A memoised search over (drips left, squares explained) counts
distinct answers, capped at two, with a pruning rule (every unexplained
square must still be paintable by a drip left of its colour). A search
that runs out of its node budget is treated as ambiguous and rejected.
The band is the lower of two ratings: by drips to place (Kids up to 3,
Easy 4-5, Medium 6, Hard 7-8, Expert 9 or more) and by layers to untangle,
the most drips in one chain each showing over the one before (Kids 1,
Easy 2, Medium 3, Hard 4, Expert 5 or more); `rating_basis` is
`drips_and_layers`.

**Guarantees.** Every painting has exactly one answer, proven by the
search; the tests re-prove it for small bands by trying every column for
every drip in every drop order. Every drip shows somewhere in the picture.
The answer key repaints the picture exactly (checked before the page is
returned). The metadata holds `unique`, `difficulty`, `rating_basis`,
`drips`, `layers`, `overpainted_cells`, `search_nodes`, the `solution` (each
drop's step, drip, colour, length and column) and `share`, the painting as
a letter grid for sharing. The structured data (`kind: "grid"`) holds the
painting as `cells` (colour names, null for bare wall), the drip showing in
each square as `solution`, the cards as `drips` and a drop order as
`order` (`[drip, column]` pairs, 0-based).
