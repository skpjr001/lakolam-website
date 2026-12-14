---
title: "Turk's Head"
blurb: "Turk's head knots by leads and bights — on a rod in 3D, as a flat pin diagram, or as a tying chart with every over and under"
category: craft
version: "1.0.0"
---
The sailor's woven band: a single rope plaited round a cylinder, drawn in 3D, as a flat pin diagram, or as a tying chart.

## What it is

A Turk's head is a decorative knot that wraps round a cylinder (a rail, a
tiller, a bell rope, a wrist) as a closed, woven band. It is described by
two numbers. The **leads** are the strands you see side by side across the
band: the rope goes round the cylinder that many times. The **bights** are
the scallops along each edge, where the rope turns back. In a regular Turk's
head the rope goes over, under, over, under at every crossing all the way
round, and a knot of `L` leads and `B` bights crosses itself `(L − 1) × B`
times. It is tied from a single rope when leads and bights share no common
factor (3 and 5 do; 3 and 6 do not, and give two separate loops).

Each page shows one knot in one of three ways:

- **On the cylinder**: the knot tied round a wooden rod, drawn in 3D with
  the rope riding up over the strands it crosses and down under the
  others.
- **Flat**: the knot laid out as a ring, with the top edge's bights round
  numbered pins on the outside and the bottom edge's round lettered pins in
  the middle, every pass numbered in the order it is laid, and a table of
  the tying order.
- **Chart**: the cylinder unrolled into a rectangle. The pins run along the
  top and bottom edges, each pass is a straight line from pin to pin with
  its number, and every crossing carries an O or a U: what the later pass
  does there.

The rope can be followed round once, or twice or three times beside itself
for the fuller doubled and tripled look.

## How to use it

To tie the knot, use the chart or the flat diagram as a plan. Stick pins
(or tape marks) round a tube or a piece of card at the top and bottom pin
positions, numbered as on the page. Start at pass 1 and lay the rope from
pin to pin in the numbered order. The table under the drawing says, pass by
pass, which pins the rope runs between and whether it goes over (O) or
under (U) each pass it meets that is already laid. Early passes meet
nothing, so they show a dash. On the chart, the letter at each crossing is
what the later pass does there. The left and right edges of the chart are
the same line round the cylinder: a pass that leaves on one side comes
back on the other. When you reach the start again, the knot is closed. For a
doubled or tripled knot, lead the end round again beside the first pass,
keeping to the same side, and over and under exactly as it does. Tuck the
two ends away underneath.

To enjoy the 3D view, follow one rope with your finger and check that it
goes over and under in turn. Count the bights round the top edge.

## Purpose

Turk's heads are among the most loved pieces of decorative ropework: grips
on oars and railings, napkin rings, bracelets, woggles. Working one out by
hand is fiddly. A page that shows the finished knot, its pin plan and its
exact over-and-under sequence lets a beginner tie it first time and lets an
experienced knotter try sizes they have never tied. The 3D view is also a
handsome plate in its own right.

## History

Sailors tied Turk's heads on ships' rails, stanchions and bell ropes for
centuries, as decoration and as a non-slip grip. The name compares the knot
to a turban. Clifford Ashley's *The Ashley Book of Knots* (1944) gives many
sizes and methods for tying them. Later
knotters worked out the general rule for any number of leads and bights,
and the grid and pin charts used to tie large ones. The single strand needs
leads and bights with no common factor, an old knotters' rule that is also
a fact about torus-knot shadows.

## This implementation

- **Spec knobs:** `view` (`cylinder` default, `flat`, `chart`), `leads`
  (2-12, default 3), `bights` (2-24, default 5), `passes` (1-3, default 2:
  times round), `rope` (thickness as a share of the room between parallel
  strands, 0.3-0.9, default 0.62), `palette` (`manila` default, `hemp`,
  `cotton`, `navy`, `red`, `green`, `rainbow`: each pass round and each
  loop its own colour), `rod` (draw the wooden rod; off shows the back of
  the knot through the front), `numbered` (pass numbers on the flat
  diagram), `label`, `width`, `height`, `margin`, and the camera: `yaw`
  (-180-180°) and `pitch` (-90-90°) turn the view about the rod from its
  usual place, and `distance` (1-10) moves the eye away. Out-of-range
  values are clamped and reported as `requested_<field>`.
- **Generation:** on the unrolled cylinder (`u` round the circumference,
  `v` along the axis from −1 to +1) the knot is `u = L·t`, `v = w(B·t)`,
  where `w` is an even wave falling strictly from +1 to −1 (a triangle wave
  with rounded tips; straight for the chart). Two passages meet where
  `t₂ = t₁ + 2πk/L` and `B·t₁ ≡ −B·t₂`, which gives `(L − 1)·B` crossings.
  The curve is one loop when `gcd(L, B) = 1`, else `gcd(L, B)` loops turned
  `2π/B` apart. Bight `p` of loop `j` sits at `u = π(L·p + 2j)/B`: top pins
  at multiples of `2π/B`, bottom pins between them when `L` is odd. The
  crossings are found on the strip (wrapping round the seam) by a gridded
  segment sweep on closed intervals with de-duplication. Over and under are
  assigned by walking each loop and alternating, searching the loops'
  starting phases until every crossing has one strand on top. The rope's
  height follows a half cosine between crossings: +1 over, −1 under. In 3D
  the strip is wrapped round a rod of radius 1 with the rope's distance
  from the axis raised by that height. Extra passes are offset sideways on
  the surface. The view is an orthographic camera from a seeded side,
  looking 18° down. The rope is drawn as short tube segments in depth
  order (painter's algorithm), the part behind the rod before it and the
  part in front after it. Each segment is a shaded band with an outline,
  a highlight, a shadow side and the slant marks of a laid rope, with
  round outer corners where a bight is seen edge-on. The flat diagram maps
  the strip to a ring (top edge outside), finds the crossings again on the
  page, and cuts the under rope with a slanted cut along the edge of the
  rope on top. The tying table lists, for each pass, the pins and the O/U
  for every crossing with an earlier pass.
- **Solving:** nothing to solve. This is a pattern to tie.
- **Guarantees (tested):** deterministic per seed, and seeds show the knot
  from different sides. The crossings found number exactly `(L − 1)·B`,
  for the rounded and the straight-line forms, including sizes with a
  common factor. Along every loop the passages alternate over and under
  all the way round, and each crossing has exactly one strand on top. The
  rope's height is positive at every over-passage and negative at every
  under-passage. There is one closed strand exactly when `gcd(L, B) = 1`,
  each loop closing after `L/gcd` turns. The bights sit on the predicted
  pins, and every pin is used once on each edge. The tying table has `2B`
  rows and names every crossing exactly once. On the flat page every
  crossing found among the drawn ropes puts the strand the weave says is
  over on top, and the drawn ropes cross exactly `(L − 1)·B·passes²`
  times: the passes round never cross each other anywhere else. Meta
  reports `alternating`, `single_strand`, `strands`, `crossings` and
  `crossings_formula`, the `rating_basis`, and on flat pages
  `page_agrees` and `page_crossings`. When leads and bights share a factor,
  the page is drawn and labelled as that many separate loops.
- **Caveats:** the 3D view uses the painter's algorithm on short segments,
  so a crossing seen exactly edge-on at the rod's silhouette can look
  ambiguous; the flat diagram and the chart are exact. Real knots are
  tied more loosely or tightly than drawn, and the rope's lay is a drawing
  convention.
- **Structured data:** `kind: "turkshead"`, leads, bights, strands, passes
  and the tying rows (pass, pins, O/U sequence).
