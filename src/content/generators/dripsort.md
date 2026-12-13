---
title: "Drip Sort"
blurb: "Drip Sort: tip each ledge so every colour drip lands in its matching slot."
category: puzzle
version: "1.0.0"
---
Tip the ledges so every drip of paint runs down the wall into the slot of its own colour.

## What it is

A row of paint drips hangs at the top of a wall, each a different colour, and a row of
slots waits at the bottom, one for each colour — but not in the same order. Between them,
little ledges stick out of the wall. Each ledge tips either left or right, and you decide
which way every ledge starts. The catch: a ledge flips over each time a drip rolls off it,
so the drips that come later meet the ledges the other way round.

## How to play

- The drips fall one at a time, starting with the one on the left (drip 1), then drip 2,
  and so on.
- A drip falls straight down its column. When it lands on a ledge it rolls one column the
  way the ledge tips, then keeps falling from the row below. If the ledge tips toward the
  side of the wall, the drip just drops straight down.
- As soon as a drip has rolled off a ledge, that ledge flips to tip the other way.
- Decide which way every ledge starts so that every drip ends in the slot with its colour.
  Each drip and slot also carries its colour's letter: R red, Y yellow, B blue, O orange,
  P purple, G green and N brown.
- Mark each ledge on the page by drawing which end is down. There is exactly one way to
  set the ledges.

Tip: follow drip 1 first. It meets every ledge in its starting tilt, so it tells you the
most. Then follow drip 2, remembering which ledges drip 1 has already flipped.

## Purpose

Drip Sort is a puzzle of cause and effect over time. Every ledge is a switch with a memory,
so you must track a changing board in your head, plan backwards from where each drip has to
end, and notice when a choice cannot be settled yet and must wait for a later drip. It
trains careful step-by-step simulation, working backwards and patience with a decision you
cannot make straight away.

## History

Toggle switches that change state each time something passes through them are old friends
of mechanical toys and marble machines: a marble rolls down a ramp, tips a flipper, and the
next marble goes the other way. With enough flippers a stream of marbles can count, sort and
even add up binary numbers. Drip Sort turns that machine into a pen-and-paper puzzle: instead
of watching the marbles, you set the flippers so the run comes out right, and paint drips
stand in for the marbles.

## This implementation

**Spec knobs.** `difficulty` (Kids to Expert); `columns`, the number of drips, 3-7 (null =
chosen by the band: Kids 3, Easy 4, Medium 5, Hard 6, Expert 7); `rows` of ledges, 2-9 (null =
as many as columns); `style`, `colour` (paint colours with letters) or `ink` (black ink,
letters only); `cell` size, 16-96 pt; `line` weight, 0.3-4 pt. A value moved into range is
reported in meta as `requested_<field>`.

**Generation.** A random set of grid cells gets ledges and the drips get distinct pigments in
a random order. A hidden starting setting is hill-climbed until the drips land in different
slots, in an order different from the one they start in; ledges no drip reaches are removed
(they would change no route, and their tilt would be free); the landings become the slots.
The board is kept only if the proof below finds exactly one setting. The trail wobble of the
drawn drips comes from its own seed stream and never changes the puzzle.

**Solving.** The proof follows every drip in release order through every starting tilt it
could meet. A candidate is a partial setting: the ledges met so far, how each started and how
each tips now. When a drip meets an unset ledge its candidate splits in two; a candidate whose
drip lands in the wrong slot is dropped. At the end, a candidate that never met some ledge
stands for two settings per such ledge. This is an exhaustive count with cap 2; a board whose
candidates pass 20,000 is rejected as unproved, never called unique. Tests re-check every
answer by replaying the falling rule, and re-prove uniqueness by trying every one of the 2^k
settings.

The band is the hardest reasoning the proof needed (`rating_basis` in meta): **Expert** when a
ledge's tilt is settled only by a drip two or more after the first drip to reach it
(`lookahead` ≥ 2); **Hard** when only by the next drip (`lookahead` 1); **Medium** when each
drip settles its own ledges but one drip meets three or more new ledges at once
(`ledges_at_once`) or ledges are passed again four or more times (`repasses`); **Easy** when a
drip meets two new ledges at once or the board has four or more ledges; **Kids** otherwise.
Board size steers the search toward a band (more drips give more chances for a late
decision); if no layout reaches the requested band, the nearest band any board reached is
served and the request is kept as `requested_difficulty`. Small boards (3 drips) rarely reach
Expert.

**Guarantees.** Exactly one starting setting lands every drip in its slot (`unique: true`);
every ledge is reached by some drip; the drips never start in the slots' order. The answer
key draws each ledge tipped the way it starts, with an arrow the way it rolls, and every
drip's route to its slot. The structured data (`kind: "dripsort"`) holds `columns`, `rows`,
the `drips` (pigment names, released left to right), the `slots`, the `ledges` as `[row,
col]` and the `solution` (each ledge's starting tilt, `"left"` or `"right"`); a test rebuilds
the board from it and replays the answer.
