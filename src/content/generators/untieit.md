---
title: "Untie It"
blurb: "Untie It — undo a tangled loop of rope with Reidemeister moves in the proven fewest moves"
category: puzzle
version: "1.0.0"
---
A loop of rope lies in a tangle. It is not really knotted — untie it in the fewest moves.

## What it is

A drawing of one closed loop of rope that crosses over and under itself
many times. However tangled it looks, the loop is really a plain ring (or,
in the knotted versions, a trefoil or a figure-eight knot with a few extra
tangles). You undo the tangle one move at a time, and the page tells you
the fewest moves it can be done in.

## How to play

Untie the loop using only three moves:

- **Untwist (R1).** Where the rope makes a small loop that crosses itself
  once, with nothing passing through the loop, straighten it out. One
  crossing goes.
- **Pull apart (R2).** Where one strand lies over another at two crossings
  next to each other — over at both, with nothing else between them — pull
  the two strands apart. Two crossings go.
- **Slide (R3).** Where three strands make a small triangle and one of them
  passes over (or under) both of the others, slide that strand across the
  crossing of the other two. No crossing goes, but the tangle changes
  shape, and new moves may open up.

No move may add a crossing. Between moves you may reshape the rope as much
as you like without passing it through itself — even swinging a loop round
the outside of the picture; only the three moves count.

You win when no crossings are left: a plain ring. In the knotted versions
you win when only the knot itself is left: three crossings for a trefoil,
four for a figure-eight. Try to finish in the number of moves printed at
the top. It is the true fewest: there is no shorter way.

A handy habit: redraw the rope after each move, simpler each time. The
answer key shows every step, with the place of each move shaded.

## Purpose

Untie It turns a real piece of mathematics into a hands-on puzzle. Seeing
which strand lies over which, spotting a removable loop or a pair of
strands that pull apart, and noticing when a slide is needed to unlock
progress all train careful looking and planning ahead. It is a gentle
first meeting with knot theory, a reminder that a messy-looking problem
can be simple underneath, and a good companion for anyone who untangles
garden hoses, cables or climbing ropes.

Ropes on this page are diagrams for a puzzle, not instructions for tying.
Learn load-bearing knots from a qualified instructor; a page is not a
safety certificate.

## History

Knot theory began in the 1860s and 1870s when Peter Guthrie Tait, following
an idea of Lord Kelvin that atoms might be knotted vortices, set out to
list knots by their number of crossings, helped by Thomas Kirkman and
Charles Little. Kurt Reidemeister proved in 1927 (independently of James
Alexander and Garland Briggs) that two drawings show the same knot exactly
when one can be turned into the other by his three moves — untwist, pull
apart, slide — and flat reshaping. Deciding whether a drawing is the
unknot turned out to be deep: Wolfgang Haken gave the first algorithm in
1961, and some tangled unknots cannot be undone without first adding
crossings. Every puzzle here avoids those: it can always be finished
without ever adding one.

## This implementation

**Spec knobs.** `difficulty` (Kids to Expert); `target` — `unknot` (untie
it completely), `trefoil` or `figure-eight` (tidy it to that knot); `size`
(side of the drawing, 200-700 pt); `rope` (rope thickness, 2-20 pt);
`line` (rope outline, 0.3-4 pt); `palette` (manila, red, blue, green, or
mono for black-and-white printing); `legend` (a key to the three moves
under the drawing). A size knob outside its range is clamped and reported
as `requested_<field>`.

**Generation.** A diagram is a signed Gauss code: the crossings met going
once round the rope, each passage over or under, and each crossing's sign.
That fixes the order of the four rope ends round every crossing, so the
faces can be read off, and a code is a real flat drawing exactly when it
has two more faces than crossings. The moves are exact operations on the
code: R1 deletes a crossing met twice in a row (a one-sided face), R2
deletes the two corners of a two-sided face whose strand is over at both,
R3 reverses the order of the crossings along each side of a triangular face
that is not alternating. A puzzle starts from the finished diagram (the
plain loop, either trefoil, or the figure-eight) and is scrambled with
crossing-adding moves — kinks and pushes of one strand across another
through a shared face — and slides, up to the band's number of extra
crossings. Several scrambles in the band are compared and the most
interesting kept (slides and pull-aparts in the solution count for it,
loose loops against).

**Solving.** States are diagrams in a canonical form (the smallest reading
over every starting point and both directions), and the moves are those
that add no crossing, so the space is finite. The par is the length of a
shortest move list, proved by breadth-first search (`lako_statesearch`)
within a node budget; a scramble whose search runs out of budget is never
used. The number of shortest move lists is counted (cap 2) and reported as
`unique_optimal`; puzzles are rated by par and crossings to remove,
whichever is harder (par up to 2 and up to 3 extra crossings Kids; par 3
or 4 extra Easy; par 4 or 5-6 extra Medium; par 5 or 7-8 extra Hard; par
6 and up or 9 and up extra Expert), recorded with `rating_basis`.

**Drawing.** The diagram's faces are refined into a triangulation and laid
out by a reweighted Tutte embedding (no folded triangle for any positive
weights), then relaxed by forces that never fold a triangle, over several
outside faces and settings; the best-scoring drawing is smoothed into rope
with gaps at every under-crossing. A smooth curve is used only when its
self-crossings match the code one for one; otherwise the planar polyline
is drawn.

**Guarantees.** Every page is solvable without adding a crossing, and the
printed par is the proven fewest moves (`solvable`, `par_proven`, `par`);
the shortest move list need not be the only one (`unique_optimal` says
whether it is). The start is the stated knot: its normalised Kauffman
bracket, which no move changes, equals the knot's own, and the answer's
moves, replayed one by one, keep that bracket, remove the crossings their
kinds say and end on the knot's minimal diagram after exactly par moves; a
separate breadth-first search confirms nothing shorter exists. Tests read
the drawing back — the rope's own crossings in order, over or under from
which pass is drawn through, signs from the directions — and compare it
with the code. The structured data (`kind: "knotdiagram"`) holds the start
as a PD code, a signed Gauss code and the crossing signs, the target knot
and its crossing number, the par, and a shortest solution, each move with
its kind, the crossings and face it works on, and the Gauss code after it.
