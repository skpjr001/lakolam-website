---
title: "Name That Knot"
blurb: "Name That Knot — a worksheet of numbered drawings of practical knots in shaded 3D rope to name from a word bank, with an answer key"
category: puzzle
version: "1.0.0"
---
Eight knots drawn in shaded rope, a word bank of names: can you tell your bowline from your sheet bend?

## What it is

A worksheet of numbered drawings of finished practical knots, each in its own panel with a line underneath. A word bank at the foot of the page lists every name you need, shuffled, and by default a couple of names that match no drawing. The answer key shows the same drawings with each name written in. Easy sheets draw from the simplest knots (overhands, figure-eights, the reef knot and other quick ones), medium sheets add the everyday loops, bends and hitches, and hard sheets draw from all of them, including the timber hitch and the fisherman's knots.

## How to play

Look at each numbered knot and write its name on the line under it. Every name you need is in the word bank; when the sheet says so, a few names there match no knot, so cross names off as you use them. For a harder sheet, play without the word bank and name the knots from memory. Some knots look almost the same in a picture, such as the reef and granny knots, or the overhand loop and the slip knot: a sheet never shows both of such a pair, and never puts the other one in the word bank, so every drawing has one right name. Check your answers against the answer key, then try tying each knot with a piece of cord.

Where a knot on the sheet could hold a person or a heavy load, the page carries a safety line. Learn load-bearing knots from a qualified instructor; a page is not a safety certificate.

## Purpose

A quick check for a knots session or a badge, a warm-up for a sailing or climbing lesson, a quiz for a camp evening, or homework after a knot-tying class. Recognising a knot by eye is the first step to checking one: a climber checks a partner's figure-eight loop, a sailor checks a bowline, a scout checks a reef knot is not a granny.

## History

Knot recognition has always been part of learning knots: sailors were tested on the knot board, and scout knotting badges have asked for knots to be named as well as tied for more than a century. The names are the traditional ones; most knots have several, and the sheet uses the common one. The Ashley Book of Knots (1944) gives the numbers knot-tyers use to say exactly which knot is meant; the answer data carries them.

## This implementation

**Spec knobs.** `difficulty`: `easy`, `medium` (default) or `hard`; `kids` is served as easy and `expert` as hard, noted as `requested_difficulty`. `count`: knots on the sheet, 4-12 (default 8); easy has only 7 knots that never look alike, so a larger count gets 7, and any count moved is noted as `requested_count`. `bank`: print the word bank (default on). `distractors`: extra names in the bank that match no drawing, 0-6 (default 2; a larger value is clamped and noted as `requested_distractors`). `colour`: `natural`, `climbing`, `sailing`, `garden` or `mono`. `page`: `letter` or `a4`; `landscape`. `yaw`, `pitch` and `distance` turn, tilt and pull back every drawing together (clamped to -180-180, -90-90 and 1-10 and reported as `requested_yaw` and so on).

**Generation.** Each knot is rated by the crossings in its finished front view (a doubled strand counts once, a kids-rated knot counts as easy). The seed picks one knot of the requested band first, then fills the sheet from the band's pool in shuffled order, skipping any knot that looks like one already chosen, and shuffles the order on the page. The look-alike sets are: reef and granny knots; half hitch and two half hitches; overhand loop and slip knot; water knot and flat overhand bend; fisherman's and double fisherman's knots. Distractors are drawn from the knots not on the sheet and not a look-alike of any drawing; the bank is the answers and the distractors, shuffled. The drawings are shaded 3D rope from the `lako-rope` models, one camera per panel fitted to the same box.

**Solving.** Each drawing has exactly one right name in the bank: every drawing is a different knot, no two drawings and no drawing and bank name come from one look-alike set, and the bank's names are distinct.

**Guarantees.** Meta records `answers_checked: true` when the sheet passes its check (every drawing a different knot, no look-alike pair on the sheet or between a drawing and a distractor, the bank's names distinct and holding every answer, no knot above the band and at least one at it), plus `difficulty`, `rating_basis` (the hardest knot on the sheet), the knots, the count and whether any knot is load-bearing. The structured data (`kind: "knotquiz"`) holds the items (number, knot id, name, family, Ashley number), the bank in printed order, whether it is shown, and the distractor names; the tests rebuild the answers from it and re-check them. The answer key ships as an aux page with each name in a solution layer.
