---
title: "Gallery"
blurb: "Gallery — procedural specimens grown from a single dot, drawn at any moment of their growth"
category: design
version: "1.1.0"
---
Specimens that grow from a single dot: draw a flower, a shell or a chair at
any moment of its growth, or a whole sheet of one species' individuals.

## What it is

A window onto the Lakolam gallery, a collection of procedural entities —
plants, shells, crystals, objects. Each entity is a recipe that builds a
finished drawing in which every stroke knows when it is drawn: the stem
first, then the petals opening together, then the centre dotted in. So the
same specimen can be shown complete, half-grown, or just begun, and every
stage is exactly the finished drawing cut back in time — nothing moves,
strokes only lengthen.

## How to use it

Pick an entity and a growth. At growth 1 you get the finished specimen; at
0.3 or 0.6 the drawing as it was part-way through, framed exactly as the
finished one so a run of stages lines up perfectly side by side or as the
frames of a film. Change the variant to meet another individual of the same
species — related, never identical — or lay out a sheet of them like a
naturalist's plate. Print the line drawing in ink or sepia to colour in or
frame, or the botanical style for a ready-coloured study.

Some specimens can also be redrawn. Those that know their own shape —
the sphere and its shadow, the tone swatch — can be drawn in another pen
technique: hatching, cross-hatching, stippling, engraving, a single
unbroken line, a blueprint. Those built from solid objects — the still
life, the little city — can be seen from another viewpoint: isometric,
two- or three-point perspective, a fisheye, a front-top-side plan. Hide
the construction lines to keep only the finished drawing.

## Purpose

Growth made visible: how a form is built, in what order, and how a family of
individuals varies around one design. Good for nature-study pages, specimen
plates, time-lapse animation frames, and as a playground for anyone writing
new procedural entities.

## History

Drawings of growth stages go back to the herbals and to Goethe's
*Metamorphosis of Plants* (1790); D'Arcy Thompson's *On Growth and Form*
(1917) made the case that form is the record of growth. Procedural plant
modelling — Lindenmayer's L-systems (1968) and Prusinkiewicz's *The
Algorithmic Beauty of Plants* (1990) — showed that the order of construction
can itself be the model. The gallery keeps that order with every stroke.

## This implementation

- **Spec knobs:** `entity` (an id from the gallery; the schema lists them;
  default `sunflower`); `variant` (which individual, 0, 1, 2 …); `params`
  (an object handed to the entity, which fills in its own defaults and
  refuses unknown or out-of-range fields); `growth` (0-1, default 1: how far
  grown); `layout` (`single`, or `sheet` of `count` individuals, 2-64,
  default 9); `line_scale` (stroke width multiplier, 0.25-4, default 1);
  `ink` (`ink` black and greys, `sepia`, `botanical` with each kind of
  stroke its own colour); `technique` (absent by default: one of
  `outline`, `dashed`, `hatch`, `cross_hatch`, `contour`, `stipple`,
  `halftone`, `line_screen`, `iso`, `one_line`, `engrave`, `scribble`,
  `blueprint`); `view` (absent by default: `{kind, yaw, pitch}` with `kind`
  one of `front`, `side`, `top`, `multiview`, `cavalier`, `cabinet`,
  `isometric`, `dimetric`, `trimetric`, `one_point`, `two_point` (the
  default kind), `three_point`, `fisheye`, `stereographic`, `panorama`,
  `reverse`; `yaw` -180-180 and `pitch` -89-90 degrees, absent = the view's
  own angles); `construction` (`show`, the default, or `hide`). Absent
  `technique` and `view` and `construction: show` draw exactly what the
  bridge drew before these knobs existed (a golden table of 40 pages
  checks SVG, meta and data byte for byte).
- **Generation:** the Lakolam seed names a species, `Pulse(seed).child(
  "gallery/species")`, and `variant` an individual of it,
  `species.individual(variant)`; a sheet shows variants `variant …
  variant + count − 1`. The entity grows its finished geometry once; the
  page is that geometry cut to `growth` (each stroke's visible prefix by
  arc length). Each specimen is fitted to the bounds of its *finished*
  growth (a sheet at one common scale, a short last row centred), so the
  frame is the same at every growth. Strokes keep the entity's widths ×
  `line_scale` × the square root of the fitting scale (held to ½–2×); a
  zero-length stroke is drawn as a disc, and a finished closed `fill`
  stroke is filled. Layers: the ground is `background`; every stroke is its
  own ordered layer — dots and contours `lines`, skeletons `construction`,
  details and hatching `decoration`, filled shapes `fill` — numbered by its
  rank in growth order (window start, then specimen, then drawing order),
  so Lakolam's draw-on animation replays the growth. The structured data
  (`kind: "entity"`) gives the entity id and version, the pulse, and every
  mark's ink, time window and rank (each specimen's on a sheet); meta gives
  the entity, its version, family, the species and pulse codes, the growth
  digest, and how many marks exist and how many are drawn.
  `technique` asks the entity for its *form* (closed regions with a tone,
  marked edges) and redraws it with `lako_gallery_technique::restyle`: shading
  techniques replace the entity's fills and hatching and keep its lines;
  `outline`, `dashed` and `blueprint` redraw everything from the edges.
  Regions are shaded at their own tone (flat light), with the technique's
  spacing and dashes set so that they measure its defaults in points on the
  page. The new strokes nest inside each region's growth window, so a
  restyled specimen still grows. `view` asks for the form's 3D solids and
  re-projects them with `lako_gallery_projection` (hidden lines removed) at a
  scale that puts the scene's bounding sphere across the page; the
  projected strokes carry their own growth windows (near first). The two
  are not combined (a projection has no regions to shade). When either is
  set the meta adds `technique` or `view` (kind and the angles used) and
  `entity_digest` (the entity's own growth; `digest` is then the drawing's);
  clamped angles are reported as `requested_view_yaw` /
  `requested_view_pitch`. `construction: hide` leaves out every skeleton
  stroke (the `construction` layers) without moving the frame — it is
  still fitted to the whole growth — and numbers the remaining layers
  0, 1, 2 … densely; the meta records `construction: "hide"` and
  `hidden_marks`, and the data's hidden rows have `rank: null`.
  Motion assets that share the gallery's registry (clips, loops, overlays)
  are not offered here: the `entity` list holds entities only. Clips are
  not stills; they are meant to reach Lakolam through a timeline asset
  track instead.
- **Solving:** Nothing to solve.
- **Guarantees:** deterministic: the same spec and seed give a
  byte-identical page, and the entity's growth digest is in the meta.
  Growth is monotone — as `growth` rises the strokes drawn, the pieces and
  the ink never decrease (tested over 20 steps) — growth 1 draws every mark,
  growth 0 only the ground, and a stroke finished at an earlier growth sits
  exactly where it sits at growth 1 (tested). A sheet holds `count`
  specimens, all inside the page. An unknown entity or bad params are a
  clean refusal naming the problem (the unknown-entity message lists the
  ids). A `technique` or `view` on an entity without the form it needs (no
  form, no regions to shade, no 3D solids), a technique that draws nothing
  there (iso-lines of a flat tone), or both at once, is a clean refusal; the
  message names the entities that do have that form. Growth stays
  monotone with a technique, a view or hidden construction (tested), and
  every stroke stays in its role layer. Clamped `growth`, `line_scale` and
  `count` are reported as `requested_<field>`.
