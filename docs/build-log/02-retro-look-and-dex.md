# Checkpoint 2: Retro look and Dex

Checkpoint branch: `checkpoint-02` · Commit: [a6e2687](https://github.com/ahmad-a01/chrono-dash-game/commit/a6e2687)

The rectangles became a purple, retro pixel-art world, and the hero became **Dex**: small, confident, funny when he can be and serious when it counts. He carries a glowing staff and says a random one-liner on the start screen.

![Start screen](../images/preview-start-screen.png)

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `@font-face` in `<style>` | Embeds the Press Start 2P arcade font right inside the file. |
| `COLORS` | The purple retro palette: banded sky, teal glow, pink crystals, cream text. |
| `HERO_PALETTE`, `HERO_RUN_1`, `HERO_RUN_2`, `HERO_JUMP` | Dex's pixel art, drawn as grids of letters. |
| `makeSprite()` | Turns a letter grid into a tiny image once, at startup. |
| `drawSky()`, `drawHills()`, `drawGround()` | The world: stars, a clock-face moon, two hill layers, a brick ground with a glowing edge. |
| `drawObstacle()` | Stone pillars (built from 8×8 bricks) and pink time crystals. |
| `DEX_LINES`, `drawBubble()`, `wrapText()` | Dex's speech bubble and his lines. |
| `HITBOX` | A slightly smaller collision box than Dex's drawing. |
| `#rotate-hint` and touch settings | Phone-first touches: no zoom, no long-press menu, a hint to turn sideways. |

## Decisions and reasoning

### An original hero, inspired by a vibe

The starting brief was a League of Legends world with Ekko and a Mario-like feel. Those characters and looks belong to Riot and Nintendo, so Dex and his world are original: a time-bending theme (the clock moon, "time crystals"), a small hero with a weapon, and a purple retro palette, without copying anyone's character or art.

### Draw small, then scale up

Real retro games ran at tiny resolutions. Chrono Dash draws everything on a **320 × 180** screen and scales it up with smoothing turned off, so every pixel becomes a crisp square. Drawing at high resolution and trying to *fake* pixels never looks quite right.

### A forgiving hitbox

Dex's collision box (`HITBOX`) is smaller than his drawing, and crystals' boxes are narrower than their points. When a near-miss *looks* like a miss, it should *be* a miss. Players forgive a game that's generous and get angry at one that isn't.

### Phone first

Most play will be on a phone held sideways. Taps register on `pointerdown` (the moment your finger touches, not when it lifts), double-tap zoom and the long-press menu are blocked, and the layout stays clear of the notch with `env(safe-area-inset-*)`.

## Concepts

### Sprites as letter grids

Each row of `HERO_RUN_1` is a string, and each letter is one pixel:

```js
'..khhvvvvvkt',   // k = outline, h = hood, v = visor, t = staff glow
```

`HERO_PALETTE` says what color each letter means, and `.` is see-through. To redraw Dex, edit the letters. Animation is just switching between `HERO_RUN_1` and `HERO_RUN_2` as he runs.

### Parallax

Layers that are far away scroll slowly; near ones scroll fast. The far hills move at 15% of the world's speed, the near hills at 40%, the ground at 100%. That difference alone makes a flat picture feel deep.

### An embedded font

Fonts are normally separate files. Here the font is turned into text (base64) and placed inside the CSS as a `data:` URL, so the game is still one file and works offline. It's only the Latin letters, about 5 KB.

### Wrapping text yourself

Canvas can't wrap text the way HTML does. `wrapText()` adds words one at a time, measures the line with `measureText()`, and starts a new line when it gets too wide.

## Try it yourself

1. **Recolor the world:** change `skyTop` and `skyMid` in `COLORS` to a sunset orange.
2. **Give Dex a new line:** add `"Patience. Then speed.",` to `DEX_LINES`. Refresh a few times until he says it.
3. **Redraw Dex:** in `HERO_PALETTE`, change `o` (his scarf) to `'#3df2d8'`. Then try swapping a `.` for an `o` in `HERO_TOP` to make the scarf longer.
4. **Feel the parallax:** in `draw()`, change `0.15` on the far hills to `1` and notice how the depth disappears.
