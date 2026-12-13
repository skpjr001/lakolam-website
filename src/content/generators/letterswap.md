---
title: "Letter Swap"
blurb: "Letter Swap — swap scrambled, colour-marked tiles back into six interlocking words"
category: word
version: "1.1.0"
---
Six five-letter words woven into a lattice grid, their letters scrambled —
swap tiles two at a time until every word reads true.

## What it is

A 5 x 5 grid with four holes, shaped like a lattice. Its 21 tiles spell three
words across (rows one, three and five) and three words down (columns one,
three and five). The tiles are printed scrambled and coloured: **green** means
the letter is already in its right place; **yellow** means the letter belongs
somewhere else in that tile's row or column word; **grey** means it belongs in
neither. Green tiles carry a white dot and yellow tiles a white ring, so the
marks survive black-and-white printing. The page also says how many swaps the
puzzle can be solved in.

## How to play

Leave the green tiles where they are. A grey tile must move to a word it is
not currently part of; a yellow tile stays within its row or column but
changes square. A letter shown yellow only once in a word that holds two of
it means only one more copy is needed there. Work out the six words, then
swap tiles two at a time to reach them; the challenge is to finish in the
printed number of swaps, which is the fewest possible — every swap should put
at least one tile in its right place, and the best put two.

**The square grid.** Some pages use a full 5 x 5 square of 25 tiles with no
holes: every row and every column is a word, and the five words read the
same across and down (the top row is also the left column, and so on). The
colours work the same way, each tile belonging to its row and its column.
Because each word appears twice, a letter you place in row three, column
one tells you the letter in row one, column three.

## Purpose

A deduction puzzle made of words: the colours narrow each square down, the
crossing words confirm each other, and the swap target adds a planning layer.
It complements `fiveletter` (feedback on a single word) with feedback spread over
a whole grid.

## History

Swap puzzles on a lattice of crossing words became a popular daily web game
in 2022. In the classic form the daily grid is always solvable in 10 swaps,
and larger weekly grids followed.

## This implementation

- **Spec knobs:** `puzzles` (1-4 per page), `difficulty`, `cell`, `shape`
  (`lattice`, the default, or `square`; added in wave 22, and a six-word
  page is unchanged by it).
- **Square shape:** a symmetric 5 x 5 word square of five distinct words
  from the same dictionary (found by a prefix-indexed random search: row
  `i` must start with the letters the rows above put in column `i`), 25
  tiles and ten lines. Greens and swaps per band: Kids 13 and 6, Easy 11
  and 8, Medium 9 and 10, Hard 7 and 12, Expert 5 and 14 (six cycles each,
  rated by the same greens-against-swaps rule). The scramble, colouring
  and swap minimum work as below; uniqueness is proven over every
  arrangement whose five rows and five columns are all dictionary words —
  symmetric or not — by a row/column-alternating line search at
  generation, and re-proven in the tests by an independent tile-by-tile
  search (20 million node budget, running out counts as a failure). Meta:
  `shape: "square"`, `tiles: 25`, and `words` per puzzle lists the five
  rows then the five columns.
- **Dictionary:** a vendored list of about 1,200 common five-letter English
  words; answers are drawn from it and uniqueness is proven against it.
- **Generation:** six distinct words that interlock are found (a top word,
  three downs from its letters, then across words matching the downs). A
  number of tiles stays in place as greens; the rest are scrambled as a
  permutation with a set number of cycles, so the swap count is known, and
  the scramble is rejected if a repeated letter lands in place by accident or
  lets it be solved in fewer swaps. Colouring follows the game: tiles are read
  row by row, and a misplaced tile is yellow when its across word (then its
  down word) still needs that letter in a non-green square, each need used
  once — so repeated letters are marked yellow only as often as they are
  missing.
- **Solving:** a word-by-word search lists every arrangement of the same 21
  letters that keeps the greens, moves every other tile, spells six
  dictionary words and gives exactly the printed colours. The minimum swap
  count is 21 minus the most cycles the letter moves split into, found
  exhaustively because repeated letters make the split a choice.
- **Guarantees:** deterministic per seed; exactly one answer — proven by the
  word search at generation and confirmed in the tests by an independent
  tile-by-tile search with word-prefix pruning (running out of its node
  budget counts as a failure). The printed swap count is the true minimum.
  Rated by greens given against swaps needed: Kids 11 greens and 5 swaps,
  Easy 9 and 7, Medium 7 and 9, Hard 6 and 10 (the original's target), Expert
  4 and 12.

- **Structured data:** the page's `data` is `letterswap`: per puzzle, each
  tile's `[row, col]` in `cells`, the printed `scramble` letters and their
  `marks` (`"green"`, `"yellow"`, `"grey"`), the fewest `swaps`, and the
  `solution` letters with its `words` (`across` of them first, then down).
