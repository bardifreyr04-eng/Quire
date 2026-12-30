# Quire

A daily puzzle paper: sixteen logic, classic and word puzzles in one web app. Crossword, Sudoku, Skyscrapers, Kakuro, Binairo, Hitori, Nonogram, Star Battle, Slitherlink, Lights Out, Minesweeper, Fifteen, Tower of Hanoi, Cryptogram, Groups of four and Trivia.

Every generated logic puzzle is checked by a solver to have exactly one answer, and every Minesweeper board can be cleared without guessing.

## Play

Open the site on your phone and add it to your home screen:

- **iPhone:** Safari → Share → Add to Home Screen
- **Android:** Chrome → ⋮ → Add to Home screen (or Install app)

It works offline after the first visit. Progress, streaks and badges are saved on the device.

## Files

- `index.html`: the whole app (markup, styles and code in one file)
- `manifest.webmanifest`, `icons/`: home screen name and icon
- `fonts/`: Archivo, the app's typeface (SIL Open Font License)
- `sw.js`: offline support. Bump `VERSION` in it and `VER` in `index.html` with every change: open apps then reload themselves, but never mid-game.

## Updating

Edit `index.html` (or ask Claude to), commit and push to `main`. GitHub Pages republishes the site within a minute or two.
