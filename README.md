# Thinking Pegs

A calm, tap-only reasoning game for young children (built for ages 4 to 5).

Play it: https://ndure.github.io/thinking-pegs/

## Games

| Game | What it exercises |
| --- | --- |
| What's next | Repeating, growing and counting patterns |
| Odd one out | Finding the item that breaks a rule |
| Fill the grid | Working out a missing cell from its row and column |
| Same change | Analogies: apply the change in one pair to another |
| Sort it | Inferring a hidden rule from examples |
| Peg mirror | Copying, then mirroring, a peg pattern |
| Remember | Working memory: look at a peg picture, hide it, rebuild it |
| Switch | Flexible thinking: the same card is sorted by colour, shape or number, depending on the game named |

Each game has six levels. A game moves up a level after three first-try answers in a row (four where there are only two choices) and eases down after two puzzles in a row that needed help.

## Tuned for one child

The defaults follow what one child's parents reported: he plays on a phone, reads English, loves vehicles, gets over-excited by sound and fast animation, is upset by getting things wrong, would play all day, and has an adult beside him. Every default below can be changed in the grown-ups panel.

- Pictures are vehicles (car, bus, boat, plane, lorry, train). Shapes are an option.
- Celebration is calm: the answer settles into place with a line of praise. The peg burst is an option.
- The first time a new kind of puzzle appears, the answer glows and the reason is shown.
- A miss is answered with "Good try" and a clue. Nothing buzzes, shakes or turns red.
- Each round opens one level easier.
- The game closes for the day after three rounds, with the remaining rounds shown on the home screen. A grown-up can allow one more.
- Every third solved puzzle reminds the adult to ask, "How did you know?"

## How it teaches

- The first miss gives a clue about where to look. The second miss makes the right answer glow.
- Every solved puzzle states its rule in one line, and marks it on the picture where that helps.
- A puzzle type that needed help comes back after one other puzzle, or early in the next round.
- Remember is self-paced: the child chooses when to hide the picture.
- Take turns (optional): a partner solves alternate puzzles. Partner turns win pegs but do not change levels or statistics.
- The grown-ups panel shows each game's level, first-try rate and a day-by-day log, with a summary that can be copied.

## Design choices

- Tap only. No timers, no penalties, no "wrong" buzzers.
- Sound and read-aloud are off until a grown-up turns them on. With read-aloud on, the game speaks the question, the clue and the reason.
- A right answer sets off a short burst of pegs. It can be switched off.
- No streaks, countdowns or other pressure to keep playing.
- Grown-ups panel: press and hold the button at the bottom of the home screen for two seconds.

## Privacy

The game asks for no name and no account. Progress is stored only in the browser's local storage on the device. Nothing is sent to a server. The only outside request is for two web fonts from Google Fonts.

## Files

- `index.html`: the whole game (markup, styles and script in one file)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Status

Third version. The puzzle generators are checked by script (each generated puzzle has exactly one defensible answer) and every game is played through at every level in a simulated browser. The difficulty levels are an estimate and have not been validated with children. The teaching features follow general learning principles (explanatory feedback, revisiting missed material, practice near the edge of ability); nobody has measured whether this game improves reasoning outside the game. This is an enrichment game, not a therapy or assessment tool.
