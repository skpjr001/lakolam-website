---
title: "Doodle Riddles"
blurb: "Doodle Riddles — name each half-drawn picture from a word bank with decoys"
category: word
version: "1.0.0"
---
Half a drawing, a list of words: can you tell what each picture will be
before it is finished?

## What it is

A page of numbered frames, each holding a picture that has only been
partly drawn — the first lines of a cat, the first strokes of a rocket. Under
the pictures is a word bank with the name of every picture plus a few extra
words that name nothing on the page. Match each picture to its word.

## How to play

Look at each picture and imagine how it would be finished. Find its name in
the word bank and write it on the line under the frame. Every picture has
exactly one word in the bank, and every word is used at most once — but
watch out, some words in the bank do not belong to any picture.

Cross words off the bank as you use them; the last few pictures get easier.
On easier pages most of each drawing is already there; on harder ones you
see a little under half of the lines, there are more pictures, and more
words that fit nothing. Every picture shows at least its first two lines,
drawn where they belong in the whole picture, so you can always picture
where the rest would go.

## Purpose

Visual closure — recognising a whole from a part — is a core reading and
drawing skill, and matching against a bank turns it into a gentle puzzle
that also practises spelling the words. Kids pages use simple everyday
pictures; harder pages use real people's doodles, which are wonderfully
varied and much harder to read from a few lines.

## History

Guessing a picture as it is being drawn is an old parlour game, and
"what will it be?" picture riddles have filled children's puzzle books for
generations. In 2016 Google's Quick, Draw! game asked people to draw a word
in twenty seconds while a neural network guessed; the millions of doodles it
collected were published as an open dataset, a record of how people actually
sketch everyday things.

## This implementation

- **Spec knobs:** `difficulty` (Kids, Easy, Medium, Hard; Expert is served
  as Hard and reported as `requested_difficulty`), `pictures` (6-12, null =
  by band), `decoys` (0-8, null = by band), `reveal` (share of each
  drawing's ink shown, 0.2-1.0, null = by band), `source` (`auto`, `icons`,
  `doodles`), `line` (drawing line weight in points, 0.5-4, default 1.6),
  `family_friendly` (default on: pictures and decoys come only from
  kid-safe words; off lets a Medium or Hard page also use the doodles kept
  out of children's pages — axe, knife, lighter, wine glass … — and is
  ignored at Kids and Easy, which are always kid-safe). Values outside a
  range are clamped and reported as `requested_<field>`.
- **Bands:** Kids — our icons, tier 1 words, 6 pictures, 75 % of the ink
  drawn, 2 decoys; Easy — icons, tiers 1-2, 8 pictures, 65 %, 3 decoys;
  Medium — doodles, tiers 1-2, 9 pictures, 60 %, 4 decoys; Hard —
  doodles, every tier, 12 pictures, 45 %, 6 decoys. Every band is
  kid-safe unless `family_friendly` is switched off.
- **Generation:** the band's entries of the `lako-sketch` word bank are
  shuffled by the seed and taken in order, skipping any entry that shares an
  accepted name with one already taken; the first ones are the pictures, the
  rest the decoys (same source and filter, so kids decoys are kid-safe too).
  Each picture's drawing is chosen by the seed among the entry's drawings,
  preferring those that read fairly: at least three strokes, the first
  two holding at most 80 % of the ink (so a page never shows a drawing
  whole), and at least two shown strokes that each hold 8 % of the ink or
  more (a tick beside a long line is still a lone line). It is
  shown by ink length, stroke by stroke in the order it was drawn: the
  band's share (`reveal`), raised when needed to the first two whole
  strokes, so no frame is a lone line. The whole drawing is fitted to its
  frame and the shown part drawn in place, so the missing part has room
  where it belongs. Frames sit 3 or 4 across; the bank is sorted alphabetically.
  Doodle bands fall back to icons while fewer than 30 doodle entries ship;
  meta `source` says which was used (`requested_source: "doodles"` when the
  spec asked for doodles and got icons).
- **Solving:** the answer key shows every whole drawing with its name and
  the decoys crossed out in the bank.
- **Guarantees:** `answers_checked` — every picture's name is in the bank
  exactly once, no bank word is an accepted name of two pictures (each word
  is used at most once), and no decoy is an accepted name (synonyms
  included) of any picture on the page. Checked before drawing; tests
  re-match the page from its structured data alone. Difficulty is honest
  to what is printed: `rating_basis` names the source, tier, the share of
  each drawing's ink shown (never fewer than its first two whole strokes)
  and the decoys. Meta also carries `difficulty`, `source`, `pictures`,
  `decoys`, `reveal` (the band's share), `min_strokes` (2),
  `family_friendly` and `answers`.
- **Data:** `kind: "doodleriddles"` with `pictures` (`n`, `key`, `source`,
  `answer`, `accepted`, `drawing` index, `reveal` (the share of this
  drawing's ink actually shown), and the whole drawing's
  `strokes` as 0-255 points), the printed `bank` and the `decoys`.
- **Credit:** pages that show doodles print "Doodles from Quick, Draw! by
  Google, CC BY 4.0" in the footer (meta `credit`); the dataset is licensed
  under Creative Commons Attribution 4.0.
