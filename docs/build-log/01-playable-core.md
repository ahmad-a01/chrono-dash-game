# Checkpoint 1: The playable core

Checkpoint branch: `checkpoint-02` (this first draft was never saved on its own, so it shares a branch with checkpoint 2)

The first version was deliberately plain: a blue rectangle, red rectangle obstacles, a light background. The goal was to get the *rules* of the game right before any art. Every idea below is still in `index.html` today, just with nicer drawings on top.

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| Tuning knobs | Named numbers at the top (`GRAVITY`, `JUMP_VELOCITY`, `START_SPEED`...) that control how the game feels. |
| `resetGame()` | Puts everything back to the start for a new run. |
| `onAction()` and `jump()` | One button does everything: start, jump, restart. |
| `spawnObstacle()` | Adds an obstacle off the right edge and decides when the next one comes. |
| `update(dt)` | Moves the world, applies gravity, checks for hits. |
| `draw()` | Paints the current moment. |
| `loop()` | Runs update and draw over and over. |
| `loadBestScore()` / `saveBestScore()` | Remembers your best score between visits. |

## Decisions and reasoning

### Rules first, art later

If the jump feels bad, no amount of art will save it. Rectangles make it easy to judge the feel honestly and change it fast.

### The hero never actually moves sideways

Dex stays in one spot on the left, and the world slides past him. That's simpler than moving the hero and a camera, and it's how most endless runners work.

### Gaps that can always be cleared

Random spacing keeps it exciting, but pure randomness could put two obstacles too close to jump between. The game works out how long a jump stays in the air and never spawns the next obstacle sooner than that (with a 15% safety margin, `SAFE_GAP_SCALE`).

## Concepts

### The game loop

A game is a flip book. Many times a second, the game does two things:

1. **update**: move everything forward a tiny bit in time.
2. **draw**: paint the result.

`requestAnimationFrame(loop)` asks the browser to call `loop` again right before the next screen refresh, which is usually 60 or 120 times a second.

### Delta time (`dt`)

Some screens refresh 60 times a second, some 120. If Dex moved "2 pixels per frame", he'd run twice as fast on a 120Hz phone. Instead, every movement is **speed × time passed**:

```js
distance += speed * dt;   // dt is the seconds since the last frame, like 0.0167
```

Now the game moves the same amount per *second* on every screen. `dt` is also capped at 1/30 s, so switching apps and coming back doesn't make everything teleport.

### Gravity and jumping

Dex has a vertical speed, `velocityY`. Every frame:

```js
player.velocityY += GRAVITY * dt;        // gravity pulls the speed downward
player.y += player.velocityY * dt;       // speed moves the position
```

A jump just sets `velocityY` to a big upward number (`-JUMP_VELOCITY`; negative means up, because screen y grows downward). Gravity slowly turns that around, which gives the natural arc for free.

### Game states

The game is always on exactly one "screen": `START`, `PLAYING` or `GAME_OVER`. Update, draw and input all check `state` to decide what to do. It's the same idea as frames in a prototype with one shared button.

### Collision: overlapping boxes

Two rectangles touch if they overlap on *both* the left-right axis and the up-down axis. That's the four comparisons in `update()`. It's called AABB ("axis-aligned bounding box") collision, and it's how most 2D games check hits.

### Saving with localStorage

Each website gets a small private storage area in your browser. `localStorage.setItem('chronoDash.bestScore', '118')` saves; `getItem` reads it back next visit. Some browsers block it (private mode), so it's wrapped in `try { } catch { }`: if saving fails, the game carries on and just forgets the score.

### Scaling to fit

The game always draws as if the screen were a fixed size, then `resizeCanvas()` scales that to fit the window, keeping the 16:9 shape. It also accounts for `devicePixelRatio` (Retina screens have 2–3 real pixels per CSS pixel) so it stays sharp.

## Try it yourself

1. Open `index.html` in a text editor (VS Code is free) and in your browser side by side.
2. **Make Dex floaty:** change `GRAVITY` from `900` to `500`, save, refresh the browser. Then try `1600`.
3. **Make it brutal:** set `SPEED_INCREASE` to `20` and see how quickly it gets hard.
4. **Reset your best score:** open the browser's developer tools, go to Application (Chrome) or Storage (Safari), then Local Storage, and delete `chronoDash.bestScore`.
