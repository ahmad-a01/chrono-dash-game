# Working on Chrono Dash

Ahmad is a designer with basic HTML/CSS who is learning how games are built. Keep code readable and commented, and explain things in plain words.

## Constraints
- The whole game is one `index.html`: plain HTML, CSS and JavaScript on a `<canvas>`. No libraries, no build step.
- Tunable values stay as named constants at the top of the script.
- Phone first (landscape), and it must work on desktop.
- Dex and his world are original. Don't use characters, art or names from existing games (e.g. League of Legends, Mario).

## Every change is a checkpoint
1. Work on a branch and open a pull request. `main` is the live site (GitHub Pages). Ahmad said Claude doesn't need to ask before merging: once a checkpoint is tested, merge its PR yourself.
2. Add `docs/build-log/NN-short-name.md` in the same PR, with: what changed (table), decisions and reasoning, concepts (each new idea explained once, where it first appears), and "Try it yourself" steps.
3. Add the checkpoint's row to the table in `docs/README.md`.
4. After merge, push the merge commit as a branch named `checkpoint-NN` (tag pushes are blocked from Claude's sessions, branches work), then mark the row Done.
