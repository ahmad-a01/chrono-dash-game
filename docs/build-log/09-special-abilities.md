# Checkpoint 9: Special abilities

Checkpoint branch: `checkpoint-09` · Pull request: [#6](https://github.com/ahmad-a01/chrono-dash-game/pull/6)

Each runner now plays differently. Tap the button in the bottom left (or press X or the down arrow) to use their ability:

| Runner | Ability | What it does | Lasts | Recharges in |
| --- | --- | --- | --- | --- |
| Dex | Slow Time | The whole world, music included, runs at half speed. | 3 seconds | 12 seconds |
| Liz | Gem Magnet | Nearby gems fly to her, and they're worth double. | 6 seconds | 10 seconds |
| Sven | Smash | The next obstacle he runs into shatters. | 3 seconds, or one hit | 12 seconds |

The **Choose your runner** cards now show each ability and what it does.

![The cards with abilities](../images/09-cards-with-abilities.png)

| Dex slowing time | Liz pulling in gems | Sven after a smash |
| --- | --- | --- |
| ![Slow Time](../images/09-dex-slow-time.png) | ![Gem Magnet](../images/09-liz-gem-magnet.png) | ![Smash](../images/09-sven-smash.png) |

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `SLOW_...`, `MAGNET_...`, `SMASH_...` | The knobs for each ability. |
| `ability` in each runner | Its name, card text, shout, timers and icon. |
| `ICON_CLOCK`, `ICON_MAGNET`, `ICON_HAMMER` | The icons, drawn as letter grids like the runners. |
| `useAbility()`, `updateAbility()` | Start an ability, and run its timers. |
| `timeScale()` | How fast the world runs right now. 1 is normal, 0.5 is half speed. |
| `pullGems()` | Moves gems toward Liz. |
| `smashObstacle()`, `spawnRubble()` | Break an obstacle and throw chunks of it around. |
| `drawAbilityButton()`, `drawAbilityEffect()` | The button, and how each ability looks in the world. |
| `onAbilityButton()`, `onPointerEnd()` | Tap handling that lets two thumbs work at once. |
| `CARD_...`, `drawCard()` | Slightly bigger cards, with room for the ability. |

## Decisions and reasoning

### Bottom left, away from the jump thumb

One thumb can jump on the right while the other uses the ability on the left. The button sits in the ground strip, so it never covers an obstacle. Its tap area is bigger than it looks, and also covers the empty strip beside the game on wide phones.

### The button is also the timer

It drains while the ability is on, then fills back up. When it's full, the frame blinks and a small sound plays, so you can keep your eyes on the obstacles.

### Dex slows down too

Only slowing the obstacles sounds stronger, but it would break the game: Dex would land before a slow, wide pair of obstacles had passed under him. Slowing everything keeps every jump the same shape. You just get twice as long to react.

### Liz gets double points

At the start of a run most gems are on the ground, and any runner collects those anyway. Making pulled gems worth double means the magnet is always worth using. She isn't protected while it's on, so she still has to dodge.

### Sven has to time it

If the smash waited forever, you'd switch it on and forget about it. With a 3-second limit, you have to pick your moment. Later in a run, obstacles come in close pairs, so anything within 0.35 seconds of the first hit breaks too. Otherwise the second one would be impossible to avoid.

## Concepts

### Cooldowns

A cooldown is two countdowns in a row. `abilityTime` counts down while the ability is on. When it reaches 0, `rechargeTime` starts counting down. When both are 0, the ability is ready.

### Slow motion by shrinking time

Since checkpoint 1, every movement is multiplied by `dt`, the time since the last frame. So slow motion takes one line: `dt *= timeScale()`. Halve `dt` and gravity, scrolling and particles all run at half speed together. The ability's own timer is updated before that line, so 3 seconds stay 3 real seconds.

### Moving toward a target

To pull a gem to Liz, the code measures how far away she is sideways (`dx`) and up or down (`dy`). `Math.hypot(dx, dy)` turns those into the straight-line distance. Dividing `dx` and `dy` by it gives a direction, and the gem takes a small step that way every frame.

### More than one finger

Browsers give every finger its own number, `pointerId`. The game remembers which finger started the jump and only ends the jump when that finger lifts. Without this, lifting your ability thumb would cut your jump short.

## Try it yourself

1. **Bullet time:** set `SLOW_SCALE` to `0.25` and `SLOW_TIME` to `6`.
2. **Whole-screen magnet:** set `MAGNET_RANGE` to `400`.
3. **Unstoppable Sven:** set `SMASH_RECHARGE` to `1`.
4. **New shouts:** change `shout` in any runner. Up to about 20 characters look good.
5. **Redraw an icon:** edit the letters in `ICON_HAMMER`. Keep it 12 letters wide and 12 rows tall.
