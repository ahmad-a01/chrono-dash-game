# Checkpoint 8: Welcome screen, and cards only the first time

Checkpoint branch: `checkpoint-08` · Pull request: [#5](https://github.com/ahmad-a01/chrono-dash-game/pull/5)

New players now meet the game properly. A **welcome screen** shows the Chrono Dash title with all three runners jogging along, and a tap leads to the **Choose your runner** cards. This happens only the first time. After that, the game remembers their runner and opens straight on the start screen, so a new run is one tap away. A **SWITCH RUNNER** button on the start screen and the game over screen brings the cards back.

![The welcome screen](../images/08-welcome.png)

![The start screen a returning player sees](../images/08-returning-player.png)

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `STATE.WELCOME`, `WELCOME_LINE` | A fifth screen, with the title and a line under it. |
| `drawWelcomeRunners()` | Draws Dex, Liz and Sven jogging together at twice their normal size. |
| `hasChosenRunner()` | Checks whether a runner has ever been saved in this browser. |
| `let state = ...` | Picks the opening screen: welcome screen for a first visit, start screen for everyone else. |
| `BACK_TO_CARDS` | The start screen button is wider and now says SWITCH RUNNER instead of RUNNERS. |
| `RUNNERS_BUTTON` | The game over button uses the same words. |

## Decisions and reasoning

### The welcome screen is for first visits only

The start screen already has the Chrono Dash title on it. Showing both to a returning player would add a tap without telling them anything new, and replaying should stay quick.

### "First time" means "never picked a card"

If someone opens the game and leaves without choosing, they haven't really met the runners yet, so the welcome screen and cards show again next time. Only picking a card counts.

### The same words on both buttons

The buttons used to say RUNNERS and CHANGE RUNNER, though they do the same thing. One label for one action is easier to learn.

## Concepts

### Nothing saved is information too

The game already saved your runner in `localStorage` (checkpoint 1 explains it). Asking for something that was never saved gives back `null`, which means "nothing here". So there's no need for a separate "has visited" note: if the saved runner is `null`, it's a first visit.

### Choosing between two values in one line

`hasChosenRunner() ? STATE.START : STATE.WELCOME` reads as "is this true? Then use the first one, otherwise the second". It's a short way to write a small if/else.

## Try it yourself

1. **See the first visit again:** open the game in a private window. Or, on a computer, open the browser's developer tools, find Local Storage under Application (Storage in Firefox and Safari), delete `chronoDash.runner` and refresh.
2. **Always show the welcome screen:** set the line to `let state = STATE.WELCOME;`.
3. **Write a new tagline:** change `WELCOME_LINE`. Up to about 36 characters fit.
4. **Change the label:** search for `SWITCH RUNNER` and write your own. Each letter is 8 pixels wide, so check that it still fits its button.
