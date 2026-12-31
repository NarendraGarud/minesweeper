# Minesweeper

Classic Minesweeper for the browser, set at sea. A small ship crosses the top of the page as you clear the board, and sinks if you hit a mine.

**[Play it here](https://narendragarud.github.io/minesweeper/)**

![A game of Minesweeper in progress on the Beginner board](docs/screenshot.png)

It is one HTML file with no framework, no build step and no server. For the reasoning behind it, see the [design document](docs/DESIGN.md).

## How to play

Each number says how many mines touch that square. Open every safe square to win. Your first square and the squares around it never hold a mine.

| Action | Mouse | Touch | Keyboard |
| --- | --- | --- | --- |
| Open a square | Click | Tap | Enter or Space |
| Add or remove a flag | Right-click | Hold | F |
| Open the squares around a number | Click the number | Tap the number | Enter or Space on the number |
| Move between squares | | | Arrow keys |
| New game | New game button | New game button | N |

Opening the squares around a number works only when you have placed as many flags around it as the number says. If one of those flags is wrong, you can hit a mine.

The **Dig / Flag** switch changes what a click or tap does. It is handy on a phone when you want to place several flags in a row.

## Boards

| Level | Columns × rows | Mines | Share of squares with a mine |
| --- | --- | --- | --- |
| Beginner | 9 × 9 | 10 | 12% |
| Intermediate | 16 × 16 | 40 | 16% |
| Expert | 30 × 16 | 99 | 21% |
| Custom | 5 to 30 each way | 1 up to the number of squares minus 9 | Your choice |

Best times are kept for the first three levels, in the browser you play in. They don't move to other devices, and clearing the site's data removes them.

## Run it on your computer

Open `index.html` in a browser. To serve it the way a website would:

```sh
python3 -m http.server 8000
```

Then go to <http://localhost:8000>.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: styles, markup and script, with comments |
| `favicon.svg` | The icon in the browser tab |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `docs/DESIGN.md` | Design document: goals, structure, rules, decisions and limits |
| `docs/screenshot.png` | The picture above |

## Deploy

Any static host works, because there is nothing to build.

**GitHub Pages.** In the repository, go to Settings, then Pages. Deploy from the `main` branch and the `/ (root)` folder.

**Render.** Create a Static Site from this repository with these settings:

| Setting | Value |
| --- | --- |
| Branch | `main` |
| Build Command | Leave blank |
| Publish Directory | `.` |

A push to `main` updates GitHub Pages. Render does the same when auto-deploy is on for the site.

## Change something

| To change | Edit in `index.html` |
| --- | --- |
| Board sizes and mine counts | The `LV` table near the top of the script |
| Colours, for day and night | The variables in `:root` at the top of the styles |
| The mine and flag drawings | The two `<symbol>` elements at the top of the body |
| How long a hold takes to place a flag | `380` (milliseconds) in the `pointerdown` listener |
| Messages | The `say(...)` calls in the script |

If you change a preset's size or mine count, old best times for that level stay in place and are no longer comparable.
