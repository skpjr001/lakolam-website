---
title: "Rope Mats"
blurb: "Flat rope mats from one rope — carrick mat, ocean plait and round Turk's-head mats, woven over and under"
category: craft
version: "1.0.0"
---
Flat mats woven from a single rope: the carrick mat, the ocean plait and a round Turk's-head mat.

## What it is

A rope mat is a flat weave made from one length of rope that goes over,
under, over, under every time it crosses itself, then is led round again
beside itself two or three times to fill the mat out. Three kinds:

- **Carrick mat**: the classic oval, the 3-lead, 4-bight Turk's head laid
  flat. Eight crossings, one rope.
- **Ocean plait**: a rectangular mat with bights all round its edge,
  `length` bights along each long side and `breadth` along each short side.
  The rope runs at 45° between pins round the rectangle, like a ball
  bouncing off the walls of a box, and weaves a diagonal lattice in the
  middle.
- **Round mat**: a Turk's head of any leads and bights laid flat as a ring,
  with bights round its outer and inner edges.

Each page draws the mat as rope, shaded and with the slant of its strands,
or as clean outlines to colour in. An option numbers the passes in the
order they are laid, shows the pins the bights go round, and prints the
tying order.

## How to use it

To tie a mat, switch on the numbers and use the page as a plan. Lay it on a
board and push pins in at the pin marks. Start at pass 1 and lay the rope
from pin to pin in the numbered order. The table under the mat says, pass
by pass, which pins it runs between and whether it goes over (O) or under
(U) each pass already laid that it meets. Early passes meet nothing, so
they show a dash. When the rope is back at the start, follow it round again
beside itself (on the same side, over and under exactly as it does) as many
times as the page shows, then sew or tuck both ends underneath. Mats make
doormats, coasters, trivets, table centres and boat fenders.

To colour, choose the line style: every stretch of rope is a closed shape.

## Purpose

Mats are the first piece of flat decorative ropework most knotters learn,
and the hardest part is keeping the over-and-under right. A drawing that is
checked to alternate everywhere, with the exact tying order, takes the
guesswork out. The rope drawings are also handsome nautical prints.

## History

Sailors made mats from old rope to stop chafe on decks, spars and
rigging, and to cover steps. The carrick mat takes its name from the
carrick bend it grows from. Clifford Ashley's *The Ashley Book of Knots*
(1944) devotes a chapter to flat knots and mats, among them the carrick
mat and the ocean plait. Laying a rectangular mat as a path bouncing off
the walls of a box is the same idea as a billiard ball's path, which
returns to its start along a single route exactly when the box's sides
share no common factor.

## This implementation

- **Spec knobs:** `kind` (`carrick` default, `ocean_plait`, `round`),
  `length` (2-15, default 5) and `breadth` (1-9, default 3) bights for the
  ocean plait, `leads` (2-10, default 4) and `bights` (2-20, default 5) for
  the round mat, `passes` (1-3, default 3: times round), `rope` (thickness
  as a share of the room between strands, 0.3-0.9, default 0.62), `style`
  (`rope` default, `line`: black outlines, white fills), `palette`
  (`manila` default, `hemp`, `cotton`, `navy`, `red`, `green`, `rainbow`),
  `numbered` (pass numbers, pins and the tying table), `label`, `width`,
  `height`, `margin`. Out-of-range values are clamped and reported as
  `requested_<field>`.
- **Generation:** the carrick and round mats are the Turk's head worked
  out on the unrolled cylinder (`u = L·t`, `v = w(B·t)`) and mapped to a
  ring. The carrick mat is stretched into an oval and turned 45°. The
  ocean plait walks the 45° path through the midpoints of a `length` ×
  `breadth` grid of cells, reflecting at each wall. Each axis is then
  warped by a monotone map whose slope is zero at the walls, so the path
  turns in a round bight at every wall while, the map being one-to-one,
  crossing itself exactly where the straight path does. The crossings are
  found on the page (gridded segment sweep, closed intervals,
  de-duplicated), and over and under are assigned alternately along the
  rope, searching the loops' starting phases. The rope is as wide as half
  the closest crossings' spacing and the tightest bend allow, times
  `rope`. Passes round are offset sideways, the crossings are found again
  among all of them, and the rope underneath is cut with a slant along the
  edge of the rope on top. Slivers shorter than the rope's width are
  dropped.
- **Solving:** nothing to solve. This is a pattern to tie or colour.
- **Guarantees (tested):** deterministic, in every kind, size, style and
  number of passes. Every crossing alternates over and under along the
  rope, and the crossings number exactly what the formula says: 8 for the
  carrick mat, `(L − 1)·B` for a round mat, `length·(breadth − 1) +
  breadth·(length − 1)` for the ocean plait. The rope is one closed strand
  (its two ends joined under the mat) exactly when the formula says:
  always for the carrick mat, when `gcd(leads, bights) = 1` for a round
  mat, when `gcd(length, breadth) = 1` for the ocean plait. Otherwise the
  mat is drawn and labelled as that many separate loops. Every crossing
  drawn puts the strand the weave says is over on top, and the drawn ropes
  cross exactly `crossings × passes²` times: no rope overlaps itself or
  its neighbours anywhere but at the weave's crossings. The tying table
  names every crossing once. Meta reports `alternating`, `single_strand`,
  `strands`, `crossings`, `crossings_formula`, `page_agrees`,
  `page_crossings` and the `rating_basis`.
- **Caveats:** the seed does not change the page: a mat is fixed by its
  kind and size. The traditional ocean plait is often worked with
  elongated, pointed ends; this one is the rectangular form with bights all
  round.
- **Structured data:** `kind: "ropemat"`, the mat, strands, passes and the
  tying rows.
