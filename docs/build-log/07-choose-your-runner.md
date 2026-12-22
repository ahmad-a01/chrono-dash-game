# Checkpoint 7: Choose your runner

Checkpoint branch: `checkpoint-07` · Pull request: [#4](https://github.com/ahmad-a01/chrono-dash-game/pull/4)

The game now opens on a **Choose your runner** screen: three cards, each showing a runner running in place at three times their normal size, with their name and a voice line that shows their personality. Tap a card and that runner jumps for joy. The card flashes, a short three-note jingle plays, and you land on the familiar start screen with the tap and hold hints.

![Choose your runner](../images/07-choose-your-runner.png)

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `STATE.SELECT` | A fourth screen. The game opens here now. |
| `CARD_W`, `CARD_H`, `CARD_TOP`, `CARD_GAP`, `CARD_SCALE` | The size and layout of the cards, as knobs. |
| `cardLine` in each runner | The voice line printed on their card. |
| `cardRect()`, `cardAt()` | Where each card sits, and which card a tap landed on. |
| `drawCard()` | Draws one card: colored stripe, little scrolling ground, big running sprite, name, and line. |
| `chooseRunner()`, `CARD_PICK_TIME` | Picking a card: it celebrates for 0.6 seconds, then the start screen opens. |
| `goToCards()`, `BACK_TO_CARDS` | A RUNNERS button on the start screen, and CHANGE RUNNER on game over, both lead back to the cards. |
| Start screen | The old arrows next to the runner are gone. The cards do that job now. |
| `g.imageSmoothingEnabled = false` | Keeps the 3x sprites crisp instead of blurry. |

| A card being picked | The start screen afterwards |
| --- | --- |
| ![Liz's card, picked](../images/07-card-picked.png) | ![Start screen with Liz](../images/07-start-screen.png) |

## Decisions and reasoning

### Choose first, then play

Choosing a character is a moment, and putting it on its own screen makes it feel like one. The start screen keeps its job: who you picked, how to play, and "tap to start". You can still change your mind from either screen.

### One tap picks

Phone players shouldn't need to tap twice. Tapping a card picks it straight away, and the 0.6-second celebration gives clear feedback before the screen changes. On a keyboard, Left/Right moves the highlight and Space or Enter picks.

### Your last pick is highlighted

The card you used last time is lifted and outlined when the game opens, so returning players can just tap it again.

### Lines that fit

Each card has room for about three short lines. Every runner gets a dedicated `cardLine` written to fit, separate from their longer start-screen lines.

## Concepts

### Screens as states, again

Adding a screen meant adding one more value to `STATE` and teaching each part of the game what to do on it: `update()` lets the world drift by, `draw()` hides the in-game runner, `drawUI()` draws the cards, and input checks which card was tapped. That's the same pattern as checkpoint 1, with one more screen.

### Layout from math

`cardRect(i)` works out where card number `i` goes. It adds up the width of all the cards and gaps, centers that total on the screen, then steps across by one card and one gap at a time. Change `CARD_W` or `CARD_GAP` and every card moves to stay centered, like auto layout in Figma.

### Scaling pixel art

The cards draw each sprite 3 times bigger (`CARD_SCALE`). Browsers normally smooth images when they scale them, which turns crisp pixels into blur, so smoothing is switched off on the small screen.

## Try it yourself

1. **Rewrite a card line:** change Sven's `cardLine`. Keep it to about 30 characters, including spaces.
2. **Bigger runners:** set `CARD_SCALE` to `4`. Then raise `CARD_H` or move things around in `drawCard()` to make room.
3. **Slower celebration:** set `CARD_PICK_TIME` to `1.5`.
4. **Change the layout:** set `CARD_GAP` to `4` and `CARD_W` to `98`.
