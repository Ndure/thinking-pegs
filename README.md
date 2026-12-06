# Thinking Pegs

A calm, tap-only reasoning game for young children (built for ages 4 to 5).

Play it: https://ndure.github.io/thinking-pegs/

## Games

| Game | Reasoning skill |
| --- | --- |
| What's next | Repeating, growing and counting patterns |
| Odd one out | Finding the item that breaks a rule |
| Fill the grid | Working out a missing cell from its row and column |
| Same change | Analogies: apply the change in one pair to another |
| Sort it | Inferring a hidden rule from examples |
| Peg mirror | Copying, then mirroring, a peg pattern |

Each game has six levels. A game moves up a level after three first-try answers in a row and eases down after two puzzles in a row that needed help.

## Design choices

- Tap only. No timers, no penalties, no "wrong" buzzers.
- After two misses the right answer glows.
- Sound and read-aloud are off until a grown-up turns them on.
- A right answer sets off a short burst of pegs. It can be switched off.
- Grown-ups panel: press and hold the button at the bottom of the home screen for two seconds.

## Privacy

The game asks for no name and no account. Progress is stored only in the browser's local storage on the device. Nothing is sent to a server. The only outside request is for two web fonts from Google Fonts.

## Files

- `index.html`: the whole game (markup, styles and script in one file)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Status

First version. The puzzle generators were checked by script (each generated puzzle has exactly one defensible answer). The difficulty levels are an estimate and have not been validated with children. This is an enrichment game, not a therapy or assessment tool.
