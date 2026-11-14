---
title: "Draw & Guess Cards"
blurb: "Draw & Guess Cards — party prompt cards to draw, act or describe, with a score sheet and timer guide"
category: game
version: "1.0.0"
---
Draw it, act it, or describe it without saying it — and get your team to
guess before the time runs out.

## What it is

A sheet of cut-out prompt cards for a team party game. Each card has a word
or two to get across, and says how: DRAW IT (a pencil), ACT IT (a star) or
DESCRIBE IT (a cloud). The dots in the corner are the card's points — one
for everyday words, two for common ones, three for hard ones. A score sheet
and a timer guide come with the cards, and every sheet you print from the
same set brings new prompts.

## How to play

Cut out the cards, shuffle them and put them face down. Split into two or
more teams. On a team's turn, one player takes a card without showing it,
and the other team starts the timer (the timer guide says how long: a
minute to draw or act, less to describe).

- **Draw it:** draw on paper so your team can guess — no letters, numbers or
  pointing at things in the room.
- **Act it:** act it out with no words and no sounds.
- **Describe it:** talk about it, but never say the word or any part of it.

If your team says the word before time is up, write the card's dots on the
score sheet. Break a rule on the card and the turn ends with no points. Take
turns, a different player each time, and the team with the most points at
the end wins.

## Purpose

A party game for any group of three or more, from a family table to a
classroom: drawing, miming and talking around a word all stretch
vocabulary and quick thinking, and the three ways to play give everyone a
turn at what they enjoy. The kids set keeps to friendly, simple words with a
picture on every card, so even early readers can play.

## History

Charades — acting out words for others to guess — was a parlour game in
18th-century France and England, and drawing a word against the clock grew
into one of the best-known commercial party games of the 1980s. Describing
a word without its obvious clues is just as old a family game. These cards
put all three together, with prompts from our own picture word bank.

## This implementation

- **Spec knobs:** `audience` (`kids`: kid-safe prompts of tiers 1-2 with a
  picture on every card; `family`: kid-safe prompts of every tier;
  `adults`: every prompt), `cards` (4-12, default 8: 2 × 2 up to 3 × 4),
  `sheet` (1-50, default 1), `mode` (`mixed`, `draw`, `act`, `describe`),
  `tier` (`mixed`, `1`, `2`, `3`; kids are served tier 2 for `3`), `pictures`
  (print each prompt's picture; null = kids only), `extras` (the score sheet
  and timer guide, default on). Clamped values are reported as
  `requested_cards`, `requested_sheet`, `requested_tier`.
- **Generation:** the deck is every word-bank entry the audience, tier and
  mode allow (act mode: only entries that can be acted), shuffled once by
  the seed, without any entry that shares an accepted name with an earlier
  one. Card position `j` on every sheet takes the tier `j mod T` of the
  deck's `T` tiers, so each sheet holds the same balanced tier counts and
  sheet `k` deals each tier's pile right after sheets `1..k`. Only past the
  end of a pile is it reshuffled and dealt again (`deck_wrapped: true`). In
  mixed mode each card takes the least-used of draw, act and describe so
  far that fits it (act only for entries that can be acted). The page is
  Letter with dashed cut lines; the score sheet has four teams by twelve
  rounds and a total; the timer guide shows seconds per mode for the
  audience (draw 60/60/45, act 60/60/45, describe 45/45/30 for
  kids/family/adults) with the full table.
- **Solving:** nothing to solve; there is no answer key.
- **Guarantees:** `distinct: true` — no two cards on a sheet share any
  accepted name, and sheets 1, 2, 3 … of one seed never repeat a prompt
  until a pile wraps; `kid_safe` — true for kids and family; tiers as asked,
  with `tier_counts` per tier, balanced to within one card in mixed; act
  cards can always be acted. Checked before drawing (`Sheet::obeys`) and
  re-checked from the structured data in tests. Meta also carries
  `rating_basis`, `audience`, `mode`, `sheet`, `deck_size`, `prompts` and
  `modes`.
- **Data:** `kind: "drawguesscards"` with `cards` (`n`, `key`, `source`,
  `prompt`, `accepted`, `mode`, `tier`, `points`, `kid_safe`, `picture`
  drawing index or null), `sheet`, `deck_size`, `deck_wrapped` and the
  `timer` seconds.
- **Credit:** when a card shows a Quick, Draw! doodle the page prints
  "Doodles from Quick, Draw! by Google, CC BY 4.0" (meta `credit`).
