---
title: "Knot Chart"
blurb: "Knot Chart — a reference poster of practical knots in shaded 3D rope, grouped by family (stoppers, loops, bends, hitches, bindings), each with its name and Ashley number"
category: printable
version: "1.0.0"
---
Every practical knot on one poster: shaded rope drawings, grouped by family, with their names and Ashley numbers.

## What it is

A reference chart of finished knots. The default page shows all 23 knots in the set, grouped under five headings: stoppers (overhand, figure-eight, stevedore, double overhand), loops (bowline, figure-eight loop, overhand loop, slip knot), bends (sheet bend, figure-eight bend, water knot, fisherman's, double fisherman's, flat overhand bend), hitches (half hitch, two half hitches, round turn and two half hitches, clove, cow and timber hitches) and binding knots (reef, granny, constrictor). Each knot sits in its own panel as a 3D drawing of real-looking rope, with its name below and, where there is one, its number in The Ashley Book of Knots. You can show one family instead, or a list of knots of your own choosing, and add each knot's one-line use.

## How to use it

Pin it up where knots get tied: a scout hut, a boat locker, a climbing wall, a garden shed or a classroom. Look up a knot by its family: a stopper keeps a rope end from running out, a loop makes an eye in the rope, a bend joins two ropes, a hitch ties a rope to a post, rail or ring, and a binding knot holds a bundle together. The drawings show each knot finished and worked snug, from the front, so you can check your own knot against the picture. To learn a knot move by move, use a step-by-step sheet for it.

Where a knot on the chart could hold a person or a heavy load, the page carries a safety line. Learn load-bearing knots from a qualified instructor; a page is not a safety certificate.

## Purpose

A wall chart for scout and guide groups, sailing and climbing clubs, camps, outdoor-education centres and anyone learning knots at home; a family chart (all the hitches, say) makes a focused handout, and a hand-picked list makes the set for one badge or one lesson. The colour choices give manila and tarred hemp, climbing-rope reds and blues, sailing white and navy, garden twine, or greys for a black-and-white printer.

## History

Knot charts are an old tradition: sailors' knot boards, framed rows of real knots tied in short lengths of rope, hung in chandleries and on ships, and printed knot charts have long been a staple of seamanship and scouting manuals. The names are the traditional ones; many knots have several, and the chart uses the common one. In 1944 Clifford Ashley published The Ashley Book of Knots, numbering nearly four thousand knots, and those numbers are still the usual way to say exactly which knot is meant. Grouping by what a knot does (stop, loop, join, hitch, bind) follows the way working knot-tyers have always sorted them.

## This implementation

**Spec knobs.** `family`: `all` (default, every knot grouped under family headings), `stopper`, `loop`, `bend`, `hitch` or `binding`. `knots`: a list of knot ids, shown in that order without headings (each panel then names its family); empty (default) picks by `family`, and a repeated knot is shown once (meta `repeats_dropped`). `columns`: 2-6, or 0 (default) to choose the count that draws the knots largest; values outside 2-6 are clamped and reported as `requested_columns`. `colour`: `natural`, `climbing`, `sailing`, `garden` or `mono`; a bend's second rope takes the palette's second colour. `uses`: print each knot's one-line use (default off). `numbers`: print Ashley numbers (default on). `page`: `letter` or `a4`; `landscape`. `yaw`, `pitch` (degrees) and `distance` turn, tilt and pull back every drawing together; values outside -180-180, -90-90 and 1-10 are clamped and reported as `requested_yaw`, `requested_pitch`, `requested_distance`.

**Generation.** Every knot is a model in the `lako-rope` library, written from first principles: rope centre lines through control points, smoothed and relaxed so that no two parts of rope come closer than a rope diameter and no rope enters a post. Each panel gets its own camera fitted to the same picture box, so every knot fills its panel; ropes are drawn as shaded tubes with gaps where they pass under, posts as wooden tubes. The column count is chosen by trying 2-6 columns and keeping the one with the largest pictures; short rows are centred. The lettering grows in wide panels (up to 1.6 times, for a single family or a short list) and shrinks, to half size at most, when the use lines would crowd the pictures. A one-family chart takes the family as its title and needs no headings. The seed is unused: the page is a pure function of the spec.

**Solving.** Nothing to solve. The library checks that each model is the knot it claims to be (the rope closed up far below the knot has the right knot invariants, and knots tied on a post match the over/under word of their tying procedure).

**Guarantees.** Meta records `model_checked: true` when every drawn model passes, at generation time, the separation check (no two rope parts closer than 0.97 diameters) and the post clearance check, plus the knots shown, their count, the column count, the load-bearing knots and `safety_line`. Every page that shows a load-bearing knot carries the safety line. No answer key ships.
