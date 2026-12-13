---
title: "Drip Rhythm"
blurb: "Drip Rhythm: drip paintings laid down to a beat; the app game catches drips in time."
category: design
version: "1.0.0"
---
A drip painting laid down by a drum beat: every drip falls on a step of the rhythm.

## What it is

Stacked bands of bright paint run across the top of the page, one for each
lane of a beat. Wherever a lane plays a note its band swells, and a drip runs
down the wall from it. Time runs from left to right, as in written music, so
the spacing of the drips is the rhythm itself: the big drips with flung
droplets fall on the first beat of each bar, chords drip from several bands
at once, and a few drips have run long, streaking far down the page. Every
seed gives a new beat and so a new painting; the colours, the wall and how
far the paint runs are yours to choose.

## How to use it

Print it as a poster, a card or a background, or use it as a colouring
reference. Read it as a score: each band is a drum or a voice, each drip one
hit, and each vertical bar line (when shown) the start of a bar. Try clapping
one band's rhythm while a friend claps another, or set the paint running
longer to make the drips reach the bottom of the page. Change the number of
bars, the steps in a bar and how busy the beat is to paint anything from a
slow march to a rattling drum fill.

## Purpose

It joins two things children love to make, paint drips and rhythms, and shows
that a pattern in time can become a pattern on the page. It makes a bright
abstract picture for walls and cards, and a gentle way into reading rhythm:
evenly spread beats look even, a syncopated beat looks it.

## History

Letting paint run and drip was taken up as a way of making pictures by
painters in the mid twentieth century, who poured and flicked paint onto
canvases laid on the floor or let it run down upright boards; drips have been
part of poster, street and graphic art ever since. The rhythms come from an
older idea: spreading a number of beats as evenly as possible across a bar
gives many of the world's traditional drum patterns, a link between music and
arithmetic described by computer scientists early this century. Drawing music
as marks along a timeline goes back to the paper rolls of player pianos.

## This implementation

- **Spec knobs:** `lanes` 3-8 (default 6); `bars` 1-32 (default 4); `steps`
  per bar 4-16 (default 8); `lines` 1-6, the rows the timeline wraps onto;
  `density` 10-100 (onsets per bar as a percentage of its steps); `chord`
  1-4, the most lanes that drip on one step; `streaks` 0-100, the share of
  drips that run long; `run` 0-300, drip length as a percentage of the
  usual; `wobble` 0-100, how much drips wander; `palette` (`rainbow`,
  `primaries`, `secondaries`, `warm`, `cool`, `full`); `ground` (`linen`,
  `white`, `night`, `kraft`); `guides` (faint bar lines); `splatter`
  (droplets flung from the downbeats). Values outside a range are held to it
  and recorded in meta as `requested_<field>`.
- **Generation:** the beat comes from Euclidean rhythms: `density × steps`
  onsets spread as evenly as the bar allows. Bars come in phrases of four,
  motif A, a neighbouring motif B, A again and a fill, each copy changing a
  step or two, so the page shows repetition with variation; every bar keeps
  its downbeat. Each onset drips in one lane, or as a chord in up to `chord`
  lanes; the lane walks up and down like a melody. Streaks are chosen per
  drip by a separate stream, so more `streaks` only ever adds streaks. Each
  lane takes a paint from the palette, rotated by the seed.
- **Drawing:** one band per lane, swelling (mostly on its lower edge, where
  paint gathers) at each note; each drip is a run of paint that narrows and
  ends in a round bead, the drip shape shared by the drip games, with its
  wander fixed along the wall so that `run` and `wobble` move every drip
  smoothly. Each drip draws its shape from a stream of its own, keyed by its
  step and lane, so changing one drip never redraws another. Bands and drips
  are ordered layers in time order, so the page draws on as the beat plays.
- **Guarantees:** deterministic per seed; every drip sits exactly on its
  step's column and every bar starts with a downbeat (`on_beat` in meta,
  checked against the beat's definition in tests); no two drips share a lane
  and step; all paint stays inside the page margins (tested over the
  extremes). Meta carries the lane paints, counts of drips, streaks and
  accents, and `rhythm`, each lane's beat as text (`x` a drip, `.` a rest,
  `|` a bar line).
- **Structured data:** `kind: "beat_pattern"`: `lanes`, `bars`, `steps`,
  `lines`, the lane `pigments`, and every hit's `step`, `lane`, `accent` and
  `streak`. A test redraws the page from the data alone and gets the same
  picture.
- **The app game:** the mobile app's Drip Rhythm plays the same beats. Drips
  fall down the lanes to buckets in time to a tempo set by the band (Kids
  84 bpm on quarter notes in three lanes, up to Expert 132 bpm with
  sixteenths in five); a tap catches a drip within the band's window
  (perfect within ±90 ms at Kids down to ±40 ms at Expert, good within twice
  that), a missed drip runs on as a streak, and a tap with no drip near breaks
  the combo. A round is checked from its tap log alone, and ends with its
  own painting drawn by this generator: perfect catches as round beads with
  droplets, good ones as plain drips, misses as streaks.
