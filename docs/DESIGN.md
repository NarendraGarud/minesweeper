# Minesweeper design document

This document explains what the game is meant to do, how it is built, and why. To play or deploy it, see the [README](../README.md). The code is in [`index.html`](../index.html).

## 1. Goals

- Play by the classic rules, with the three standard boards and custom sizes.
- Work equally well with a mouse, a finger and a keyboard.
- Never lose on the first move.
- Run on any static host, with nothing to install or build.
- Look like a game with its own character, not a grey grid.

Not included: accounts, online leaderboards, sound, multiplayer, and boards guaranteed to be solvable without guessing.

## 2. Visual design

**Idea.** A minesweeper is a real ship, so the game is set at sea. Covered squares are water, opened squares are sand, and the mines are naval mines with horns.

**The ship shows progress.** Its position is the share of safe squares opened. It starts at the left, reaches the right when the board is clear, and sinks when you hit a mine. You can see how far you are without reading a number.

**Colour.** One accent, signal red, marks the things that matter most: the New game button, flags, and the mine you hit.

| Role | Day | Night |
| --- | --- | --- |
| Page background, sea | `#0c6d78` | `#06323a` |
| Panels and board frame | `#063c44` | `#021c21` |
| Covered square | `#3fb4bb` | `#22808a` |
| Opened square | `#f6ead0` | `#0c2a30` |
| Accent | `#f04e30` | `#f04e30` |

The night theme follows the device setting. Each number has its own colour in both themes, and the numeral itself always carries the meaning, so colour is never the only clue.

**Type.** Saira Stencil One, like the lettering on a ship's hull, for the title and counters. Saira for everything else. Both come from Google Fonts, with system fonts as a fallback.

**Layout.** From top to bottom: scene, difficulty, counters and controls, message line, board, best times and help. Squares shrink or grow so that the whole board fits in the window, in height as well as width. They are at most 50 pixels wide, and at least 18 with a mouse or 30 on a touch screen. If a board still can't fit, it scrolls inside its frame. On short windows, such as a laptop's, the scene is lower to leave more room for the board.

## 3. Structure

There is one file with three parts: styles, markup and script. The script follows one rule: **input changes the state, then `draw()` updates the screen from the state.** No other function decides how a square looks.

```mermaid
flowchart LR
  A[Mouse, touch, keyboard] --> B["dig(i) or flag(i)"]
  B --> C[Game state g]
  C --> D["draw()"]
  D --> E[Board, counters, ship]
  B --> F[(Best times in the browser)]
```

| Function | Job |
| --- | --- |
| `start` | Opens the page with the last board size, or Beginner |
| `fresh` | Resets the state for a new game |
| `build` | Creates the buttons for the board |
| `size` | Works out the size of a square |
| `lay` | Places the mines after the first dig |
| `dig` | Opens squares, opens around a number, detects a win or loss |
| `flag` | Adds or removes a flag |
| `draw` | Updates the screen from the state |
| `near`, `count` | Neighbours of a square, and how many are mines |

## 4. Game state

The state is one plain object, `g`:

| Field | Meaning |
| --- | --- |
| `level` | `beginner`, `intermediate`, `expert` or `custom` |
| `c`, `r`, `m` | Columns, rows and mines |
| `mine`, `open`, `flag` | One entry per square, 1 for yes and 0 for no |
| `st` | `ready`, `play`, `won` or `lost` |
| `ms` | Time already counted, in milliseconds |
| `hit` | The mine that ended the game, or -1 |

Squares are numbered row by row, so square `i` is in column `i % c` and row `floor(i / c)`.

```mermaid
stateDiagram-v2
  [*] --> ready
  ready --> play: first dig places the mines
  play --> won: every safe square is open
  play --> lost: a mine is opened
  won --> ready: new game
  lost --> ready: new game
```

A new game can also be started at any point during play. On a very crowded custom board, the first dig can win at once.

## 5. Rules and algorithms

**Placing the mines.** Mines are placed on the first dig. The chosen square and its neighbours are left out, then `m` squares are drawn from the rest with a partial Fisher-Yates shuffle. This gives every allowed layout the same chance and never needs to retry. It is also why a custom board may hold at most `columns × rows − 9` mines.

**Opening an area.** A square with no mines around it opens its neighbours, and they do the same. The code keeps a list of squares still to visit. Calling itself for each square could run out of stack on a large empty board. Flagged squares are left closed.

**Opening around a number.** If the flags around an opened number match it, the other covered squares around it are opened. The game doesn't check that the flags are right, so a wrong flag can lose the game. This is the classic behaviour.

**Winning.** The game is won when the number of opened squares equals the number of safe squares. Flags are not required.

**Timing.** The timer starts on the first dig and is worked out from clock times, not by counting ticks, so a slow or background tab doesn't distort it. It keeps running while the tab is in the background. Best times are rounded to a tenth of a second.

## 6. Input

| Problem | What the game does |
| --- | --- |
| A phone has no right-click | Holding a square for 380 ms flags it, and the Dig / Flag switch covers repeated flagging |
| Lifting the finger after a hold also counts as a tap | That one tap is ignored |
| Some phones report a hold as a right-click too | Right-click is ignored for touch, so the flag isn't toggled twice |
| Scrolling a large board starts with a press | Moving more than 10 pixels cancels the hold |
| Tabbing through hundreds of squares is slow | Only one square is in the Tab order, and arrow keys move between squares |

**Accessibility.** Every square is a real button with a spoken description such as "Row 3, column 5, 2 nearby". Results are announced by screen readers. Keyboard focus has a high-contrast ring. The ship doesn't animate for people who have asked their device for reduced motion.

## 7. Saved data

The game saves two entries in the browser's local storage and sends nothing to a server.

| Key | Example | Used for |
| --- | --- | --- |
| `mines-best` | `{"beginner": 42.3}` | Best time in seconds for each preset |
| `mines-last` | `{"level":"expert","c":30,"r":16,"m":99}` | Opening on the same board next time |

If storage is blocked or damaged, the game still works and just doesn't remember. A game in progress is not saved, so reloading the page starts a new one.

The only outside request is for the fonts, which come from Google.

## 8. Decisions

| Decision | Alternative | Why |
| --- | --- | --- |
| One HTML file, plain JavaScript | React or another framework | The state is small and there is one screen. No build step means it can be hosted anywhere |
| Buttons in a CSS grid | Canvas | Buttons bring focus, keyboard and screen reader support. The largest board has 900 squares, which is manageable |
| Mines placed on the first dig | Place them first, then move one if it is hit | Simpler, and it keeps the whole area around the first square clear |
| Purely random boards | Boards solvable without guessing | It matches the classic game. Guaranteeing no guesses needs a solver, listed below |
| Times kept in the browser | A server with accounts | No running costs and no personal data to look after |

## 9. Limits

- Some boards can't be solved without a guess.
- Best times belong to one browser on one device, and a player can edit them.
- The colours use the CSS `light-dark()` function, which needs a browser version from about mid-2024 or later: Chrome or Edge 123, Firefox 120, Safari 17.5.
- On a phone, Intermediate and Expert boards are wider than the screen and need sideways scrolling, because smaller squares would be hard to tap.

## 10. Checks

There is no automated test suite in the repository. After a change, check the following by hand:

1. The first dig opens an area, on every level.
2. A flag lowers the mine counter, and a flagged square can't be dug.
3. Clicking a number with the right flags around it opens the rest.
4. Winning stops the timer and records a best time. Losing shows the mines and sinks the ship.
5. A custom board with too many mines is corrected to the largest number allowed.
6. Arrow keys, Enter, F and N work without a mouse.
7. On a phone, a hold places one flag, a tap digs, and the page doesn't scroll sideways.
8. Both the day and night themes are readable.
9. On a laptop, the whole Expert board is visible without scrolling.

## 11. Possible next steps

1. A no-guess mode: a solver tests each board and keeps only those that logic alone can finish.
2. Saving a game in progress, so a reload doesn't lose it.
3. Automated tests for the rules, which would mean moving them into their own file.
4. Hosting the fonts with the game, so that it makes no outside requests.
