---
title: "Drip Duel"
blurb: "Drip Duel: two players drop spreading drips; win the most columns. Printable win-in-N puzzles."
category: puzzle
version: "1.0.0"
---
Red to play: which drop wins the most columns?

## What it is

A two-player game of paint on a wall, stopped near the end. Red and Blue take
turns dropping a drip at the top of a column. It runs down to the lowest empty
cell, then spreads one cell to the left and one to the right into empty cells
that have something under them. Where red paint now touches blue paint side by
side, both turn purple, and purple belongs to nobody. When the board is full,
each column goes to the side with more blobs in it, and the side with more
columns wins.

The page shows a board with a few cells left. The side to move can finish the
game as the winner within N of its own drops, whatever the other side does.
Exactly one column does it, and nothing wins in fewer drops.

## How to play

Read the prompt: it names the side to move and N, the number of that side's
drops allowed. Find the one column to drop in first.

A drip lands on the lowest empty cell of its column. Then it spreads: if the
cell beside it on the left is empty and has a blob (or the floor) under it, it
fills that cell too, and the same on the right. So one drop can fill one, two
or three cells. After that, every red blob that sits right beside a blue blob
turns purple, and so does that blue blob. Cells above or below each other
never turn purple; only side by side.

Count each column: more red than blue is Red's, more blue than red is Blue's,
equal is nobody's. Purple counts for no one. The row of letters under the
board shows who owns each column now. Look for the drop that makes or keeps
the most columns once the board is full, and watch for drops that hand your
opponent a spread, or that turn your own paint purple. With N = 1 your drop
fills the last cells; with more, the other side gets replies in between. The
answer key shows the full board at the end, the drops of both sides numbered
in order against the longest defence, and who owns each column.

With the blank board option there is an empty board to play a whole game on
paper: take turns with two pens, Red first.

## Purpose

A counting puzzle and a strategy game in one: it trains looking a few moves
ahead, comparing columns, and seeing how one move changes its neighbours.
The colours carry letters (R, B, P), so the page reads in black ink and for
colour-blind players.

## History

Gravity games, where a piece falls to the lowest free space of a column, have
been played on upright boards for decades. Drip Duel is a new game made for
Lakolam: it keeps the falling piece but adds paint that spreads and mixes,
and scores columns instead of lines. "Win in N" problems come from chess
puzzle columns and suit any game a computer can search to the end.

## This implementation

- **Spec knobs:** `difficulty` (N: Kids 1, Easy 2, Medium 3, Hard 4, Expert
  5), `board` (`5x4`, `6x5` default, `7x6`), `cell` (20-120 pt), `line`
  (0.3-4 pt), `blank_board` (an empty board under the puzzle, default off).
- **Generation:** seeded games are played out, each drop either the one that
  scores best one drop ahead (ties at random) or a random drop leaning to the
  centre. When the empty cells left are in the range a win in N can need
  (N + 1 to 3 × (2N − 1); 2 to 3 for N = 1), the position is offered to the
  prover; the first that proves out is the page. The solver must have a real
  choice: at least two open columns for N = 1, three for longer wins. A win
  in 1 must fill every empty cell with one drop, so a Kids page is always
  three empty cells side by side in one row, and only the drop in the middle
  fills all three (and must also win the count): a first lesson in how drips
  spread. If a
  band is not found in 1,500 games the nearest band is served and
  `requested_difficulty` records the request (not seen in tests: every band
  on every board is found, 60 seeds each, in at most about 0.1 s).
- **Solving:** the rules on bitboards (one `u64` per colour, row 0 at the
  bottom). `lako_gametree::prove_win_in` proves "exactly one first drop wins
  within N, and nothing wins within N − 1" with a transposition table and a
  node budget of 400,000; running out rejects the position, never passes it.
  The main line is the winner's quickest drop against the defence that holds
  out longest, ending with the board full. A win means the board fills with
  the winner owning more columns; a draw is not a win.
- **Guarantees:** a reachable position (blobs stacked from the floor, no red
  beside blue, the side to move given — a drop fills one to three cells, so it
  cannot be read from the counts); exactly one winning column, no shorter
  win (`unique: true`, `winning_moves: 1`, `depth`, `column` 1-based, `line`,
  `choices` = open columns, `columns_now` and `columns_final`,
  `rating_basis: "win_depth"`). Every band and board is re-proved in the tests
  by a plain minimax with no table and no pruning, sharing only the rules.
  The drawing (each drip's run and wobble) comes from a separate
  `dripduel/look` stream and never changes the puzzle.
- **App:** `play` holds whole games for two players on one phone or against
  the computer: `new_game`, `state`, `tally` (who owns each column),
  `legal_drops`, `drop` (with the landing cell, the spread cells and the cells
  turned purple, for the animation), `engine_move` (strength = search depth
  1/2/4/6/8 drops by band, alpha-beta on columns owned and blobs ahead, exact
  at a full board; Kids slips to a random drop one move in two, Easy one in
  four, chosen by a hash of the board so a game always replays the same),
  `hint` (the first drop of the fastest forced win within 5, else the
  computer's best), `puzzle` (the printed page at a seed) and `defend` (the
  longest-holding reply). The first player has an edge in this game: with
  the computer playing both sides at full strength from every opening drop,
  Red won 10 of 18 games and Blue 2 (6 drawn).

**Structured data.** Every page also carries its content as JSON (`Generated::data`, never drawn): the board as printed, top row first (`cells`: `"red"`, `"blue"`, `"purple"` or null), who is to move (`to_move`), the win depth, and the answer — the one winning column (1-based) and the main line of columns to the end of the game (`line`, the winning drop first). Cells are numbered row by row from 0 where the data is a grid.
