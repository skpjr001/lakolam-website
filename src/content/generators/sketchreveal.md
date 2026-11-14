---
title: "Sketch Reveal"
blurb: "Sketch Reveal — a picture draws itself; spell its name from letter tiles before it is finished"
category: word
version: "1.0.0"
---
A picture draws itself line by line. Spell its name before it is finished.

## What it is

Each round is one simple picture, drawn the way a person drew it, one line after another. Under
it are blanks for its name and a handful of letter tiles: the letters of the name plus a few that
do not belong. The tiles can spell only one name that fits the blanks, so the picture's name is the
only right answer. On paper, each picture is shown in stages: a quarter of it drawn, then half,
then three quarters.

## How to play

1. Watch the picture draw itself, line by line.
2. Tap the tiles to spell its name in the blanks. A gap between the blanks means the name has two
   or more words. Tap a placed letter to send it back.
3. The sooner you spell it, the more points you score: 1000 at the very start, falling to 100 as the
   last line goes down. Once the picture is finished you still score 100 until the round ends.
4. A wrong word locks your tiles for 2 seconds, then the blanks clear.
5. As the picture grows, some letters appear in the blanks by themselves to help you.

On paper: look at each picture in its stages, from the smallest part drawn to the largest, and
try to name it as early as you can. Cross off the tiles you use and write the name in the blanks.
Every tile row spells only one name that fits.

## Purpose

Quick picture recognition, spelling and vocabulary. Spelling from a fixed set of tiles turns a
guess into a word check: the letters left over show whether a name can be right.

## History

Guessing a drawing before it is finished is an old parlour and party game, and a favourite on
television and in classrooms. Letter tiles come from the long line of anagram and word-tile games.
Sketch Reveal joins the two: the drawing gives the meaning, the tiles give the spelling.

## This implementation

**Spec knobs:** `difficulty` (Kids: our icons, kid-safe everyday words of 3-5 letters, 2 decoy
tiles; Easy: icons, kid-safe common words of 3-7 letters, up to two words, 4 decoys; Medium: Quick,
Draw! doodles, common words of 3-9 letters, 6 decoys; Hard: doodles, any word of 3-12 letters, up
to three words, 8 decoys; Expert is served as Hard and recorded as `requested_difficulty`),
`pictures` (1-6), `stages` (2-4 frames: 25 %, 50 %, 75 % of the ink, and the whole picture with
4), `source` (`auto` by band, `icons`, `doodles`), `cell` (tile side, 14-40 pt), `line` (drawing
weight, 0.5-4 pt). Values outside a range are clamped and recorded as `requested_<field>`.

**Generation:** pictures come from the `lako-sketch` word bank — our own icons converted to pen
strokes, and a curated set of doodles from Google's Quick, Draw! dataset. Doodle bands fall back to
icons while fewer than 30 doodle pictures fit the band (meta `source: "icons"`, and
`requested_source: "doodles"` when the spec asked for them). Entries are shuffled with the seed and
taken in order, never two with the same name; one of the picture's drawings is chosen. Tiles are
the name's letters plus decoys drawn by English letter frequency, shuffled and redrawn until they
are unique (below); after 64 failed draws one decoy is dropped, and a picture whose bare letters
already spell another name (an anagram) is skipped. The app game uses the same rounds: picture `i`
of a page is round `i` of the game for the same band and seed. Each round reveals its drawing at a
constant pen speed (Kids 24 s, Easy 20 s, Medium 16 s, Hard 12 s) with 6/5/4/3 s after, and shows
letter hints at fixed points of the reveal (Kids: the first letter at the start, then at 40 % and
70 %; Easy 50 % and 80 %; Medium 60 % and 90 %; Hard 85 %), never leaving fewer than two letters
hidden (Kids: one). A three-minute game has 6, 7, 9 or 12 rounds by band.

**Solving:** a name fits when it has as many letters as the blanks and every letter can be laid
from a different tile. Scoring: `1000 − 900 × (share of the reveal elapsed)`, in steps of 10,
100 after the reveal, 0 once the round is over; a requested hint costs 100 (never below 100); a
wrong full word locks the tiles for 2 s.

**Guarantees:** `unique` — every tile set is proved exhaustively against the combined vocabulary
(every accepted name of every icon and doodle, kid-safe or not, `vocabulary` in meta): the only
names of the blanks' length the tiles can spell are names accepted for the picture.
`rating_basis` names the band's measures (source, tier, word length, decoys, reveal speed). Tests
re-check every tile set from the page's data with an independent letter count over the whole
vocabulary, across every band. Meta also lists each picture's key, source, answer, tier, letter
count and decoys used.

- **Structured data:** the page carries its content as JSON (`kind: "sketchreveal"`): per picture
  its `key`, `source`, `answer`, the `accepted` names (letters only, the blanks' length), the
  `tiles` as printed, the `stages` fractions and the full drawing's `strokes` as 0-255 points.

**Credit:** doodles are from Quick, Draw! by Google, used under the Creative Commons Attribution
4.0 licence (CC BY 4.0); every page that shows one prints the credit in its footer.
