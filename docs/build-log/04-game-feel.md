# Checkpoint 4: Game feel

Checkpoint branch: `checkpoint-04` (made after merge) · Pull request: [#1](https://github.com/ahmad-a01/chrono-dash-game/pull/1)

The rules didn't change, but the game now *feels* better. Dex's jump responds to how long you hold, he squashes and stretches, dust kicks up under his feet, crashes hit hard, and there's sound. Game designers call this **juice**: small touches that make every action feel satisfying.

![Mid-jump, with dust left behind](../images/04-jump.png)

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `FALL_GRAVITY`, `SHORT_HOP_GRAVITY` | Gravity is stronger on the way down, and stronger on the way up once you let go. Tap = small hop, hold = big jump. |
| `JUMP_BUFFER_TIME`, `tryJump()` | A tap slightly before Dex lands still counts. |
| `onPress()` / `onRelease()` | Input now tracks when the button goes down *and* when it comes back up. |
| `SQUASH_AMOUNT`, `drawHero()` | Dex stretches tall on takeoff and squashes flat on landing, then springs back. |
| PARTICLES section | Dust when he runs and lands, sparks when he crashes. |
| `endGame()` | Crashing now freezes for a split second, shakes the screen, flashes white, and plays a crash sound. |
| SOUND section | Chiptune beeps for jump, land, every 100 points, and crashing. No sound files. |
| `drawMuteButton()`, `isOnMuteButton()` | A speaker button in the top left (or press M). Your choice is saved. |
| `DEX_GAME_OVER_LINES` | Dex says something after a crash, sometimes funny, sometimes focused. |
| Start screen | A hint: "TAP TO HOP - HOLD TO JUMP HIGH". |

![Game over, with Dex's reaction](../images/04-game-over.png)

## Decisions and reasoning

### A higher jump, but tap still clears everything

Holding now gets Dex about 69 pixels up, and the quickest possible tap still gets about 36. The tallest obstacle is 24 pixels, so a tap always clears everything. Holding is a choice you get, not a skill check you fail. Testing measured: instant tap 36 px, typical phone tap 49 px, full hold 69 px.

### Heavier on the way down

Real jumps in games are rarely "real". A symmetric arc feels floaty, so most platformers make gravity stronger after the peak (`FALL_GRAVITY = 1.6`). Dex gets up quickly, hangs for a moment at the top, and drops with purpose.

### No "coyote time" (yet)

Coyote time lets you jump a moment after running off a ledge, like a cartoon coyote. The ground here is perfectly flat, so there's no ledge to run off. It'll be worth adding if the world ever gets gaps.

### The crash freezes first

A 0.12-second freeze (`HIT_STOP_TIME`) before the shake makes the hit feel solid. Fighting games use this constantly. It's short enough that you don't notice it as a pause, only as weight.

### Sound starts on your first tap

Phones block web pages from making noise until you've touched them. The sound system switches on during your first tap, so the start tap is silent and everything after it has sound.

## Concepts

### Juice

The same game can feel dead or alive depending on feedback. Each effect here answers "did that just happen?": the stretch says *I jumped*, the dust and thud say *I landed*, the freeze, shake and spark say *that hurt*. Each one is a constant you can dial down to 0 to see what it adds.

### Press and release

Before, the game only listened for the button going *down*. Now `keyup` and `pointerup` call `onRelease()`, which sets `jumpHeld = false`. Each frame, physics checks `jumpHeld` to decide how hard gravity pulls.

### Input buffering

If you tap 0.1 seconds before landing, a strict game ignores you, and it feels like the game "ate" your input. `tryJump()` remembers the tap in `jumpBufferTime`, counting down. If Dex lands before it reaches 0, he jumps right away.

### Squash and stretch

This is one of the classic principles of animation. Dex is drawn into a box that's taller and thinner (`squash > 0`) or shorter and wider (`squash < 0`), with his feet fixed in place. Every frame, the squash eases back toward 0:

```js
player.squash += (0 - player.squash) * Math.min(1, SQUASH_RECOVER * dt);
```

This "move a fraction of the way to the target" trick is called **easing**, and it shows up everywhere in motion design.

### Particles

A particle is a tiny square with a position, a speed, an age and a lifespan. Every frame it moves, gravity tugs it, and it fades as it ages (`globalAlpha = 1 - age / life`). When it reaches its lifespan, it's removed. Dust, sparks, rain and fire in games are all this same idea.

### Synthesized sound

The Web Audio API can generate sound with no files. An **oscillator** makes a pitch, a **gain** node controls volume, and both can change over time. The jump is a square wave sliding from 300 Hz up to 720 Hz in 0.12 seconds. Old consoles made sound exactly this way.

## Try it yourself

1. **Feel the difference:** set `FALL_GRAVITY` to `1` (an even arc) and play. Then try `2.5`.
2. **Turn off the juice one piece at a time:** set `SQUASH_AMOUNT`, `SHAKE_STRENGTH` or `HIT_STOP_TIME` to `0` and notice what's missing.
3. **Make your own jump sound:** in `sounds`, change `tone(300, 720, 0.12, 'square', 0.5)` to `tone(500, 200, 0.2, 'triangle', 0.8)`.
4. **Write Dex's comebacks:** add your own lines to `DEX_GAME_OVER_LINES`. Keep them under about 25 characters so they fit on one line.
