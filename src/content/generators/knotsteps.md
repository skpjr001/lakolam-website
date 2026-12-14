---
title: "Knot Steps"
blurb: "Knot Steps — a printable how-to sheet for one of 24 practical knots (stoppers, loops, bends, hitches, bindings): numbered 3D steps with arrows, the finished knot, its names, uses and cautions"
category: printable
version: "1.0.0"
---
One knot, tied step by step: a how-to sheet with shaded rope you can follow with a cord in your hands.

## What it is

A printable sheet that teaches one practical knot. It gives the knot's name and other names, its family (stopper, loop, bend, hitch or binding), its Ashley Book of Knots number where there is one, and a line on what it is for. Below that come the numbered tying steps, each a 3D drawing of the rope so far with a dashed arrow showing where the end goes next and one sentence of instruction. A large drawing of the finished knot follows, with a caution where the knot has a known weakness.

There are 24 knots: the overhand, figure-eight, stevedore and double overhand stoppers; the bowline, figure-eight loop, overhand loop and slip knot; the sheet bend, figure-eight bend, water knot, flat overhand bend, fisherman's and double fisherman's knots; the half hitch, two half hitches, round turn and two half hitches, clove, cow and timber hitches; and the reef knot, the granny knot (shown so you can spot it), and the constrictor.

## How to use it

Take a piece of cord about an arm's length long, or two for a bend. Hitches are tied round a post, rail or chair leg. Follow the numbered pictures in order. In each picture the rope is drawn as far as you have got; the dashed arrow shows the path the end takes next, and where the arrow is broken the end goes under the rope there. The last picture is the finished knot: compare yours with it, then work the knot snug by pulling each part in turn.

Where a knot could hold a person or a heavy load, the sheet says so. Learn load-bearing knots from a qualified instructor; a page is not a safety certificate.

## Purpose

For scout and guide groups, sailing and climbing clubs, camps, classrooms and anyone learning knots at home. One knot to a page makes a handout, a poster for a knot board, or a set of cards for a knot-tying badge. The colour choices give climbing-rope reds and blues, sailing white and navy, garden twine, or greys for a black-and-white printer.

## History

Knots are older than writing: cord and net fragments survive from the Stone Age, and sailors, builders, fishers and farmers each kept their own working set. The names on these sheets are the traditional ones, and most knots have several. In 1944 Clifford Ashley published The Ashley Book of Knots, numbering nearly four thousand knots; those numbers are still the usual way to say exactly which knot is meant, and the sheet gives one where the match is certain. The teaching order used here, a picture per move with an arrow for the next tuck, is the way knots have long been shown in seamanship and scouting manuals.

## This implementation

**Spec knobs.** `knot`: one of the 24 knots, or `auto` to let the seed choose (default the bowline). `colour`: `natural` (manila and tarred hemp), `climbing`, `sailing`, `garden` or `mono`; a bend's second rope takes the palette's second colour. `lay`: draw the diagonal lay of a three-strand rope (default on). `labels`: print the instruction under each step (default on; the step numbers always show). `yaw`, `pitch` (degrees) and `distance` turn, tilt and pull back the view of every picture together; values outside -180-180, -90-90 and 1-10 are clamped and reported as `requested_yaw`, `requested_pitch`, `requested_distance`. `page`: `letter` or `a4`.

**Generation.** Every knot is a model in the `lako-rope` library, written from first principles: rope centre lines through control points (one diameter thick, over and under strands held apart at each crossing), smoothed into splines and relaxed so that no two parts of rope come closer than a diameter and no rope enters a post or rail. Each step shows a prefix of each rope plus an arrow along the next stretch of the finished path, so the steps run into the finished knot by construction. One camera per sheet keeps every step and the finished knot in the same view; ropes are drawn as shaded tubes with gaps where they pass under, and posts as wooden tubes. The page is laid out to fit: three or four steps across, the finished knot in the space left above the caution and safety lines. With `knot` set, the seed changes nothing.

**Solving.** Nothing to solve. The sheet's claim is that the drawn model is a real, tie-able knot, and the library checks it: the rope closed up far below the knot must have the right knot invariants (the overhand closes to a trefoil, determinant 3; the figure-eight to the figure-eight knot, determinant 5; the stevedore to determinant 9; the slip knot and the follow-through loops pull out to nothing; the reef and granny both give determinant 9, but the reef's Jones polynomial is symmetric and the granny's is not), and knots tied on a post are checked by the over/under/front/behind word of the rope as it is tied.

**Guarantees.** Meta records `model_checked: true` when the sheet's model passes, at generation time, the separation check (no two rope parts closer than 0.97 diameters), the post clearance check and the steps-end-in-the-finished-knot check. It also records the knot id, name, family, Ashley number (`abok`, null where there is none), step count, crossings, `difficulty` and `rating_basis`: knots are rated by the crossings in the finished front view, where a doubled strand (a follow-through) counts once and repeated turns (extra twists, a second coil) are not counted again. No answer key ships. Every knot whose page says it bears load carries the safety line.
