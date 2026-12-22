# Chrono Dash Game
An endless running game with a retro theme.

![Start screen](docs/images/preview-start-screen.png)

Run as **Dex**, a small time-bending hero with a glowing staff, through a purple pixel-art night world. Jump the stone pillars and time crystals, and see how far you get. It's made for phones first and works on desktop too.

## Play
Open `index.html` in any browser. You don't need to install or build anything.

- **Jump:** tap the screen, click, or press Space or the up arrow. Tap for a small hop, hold to jump higher.
- **Sound:** tap the speaker in the top left, or press M
- On a phone, turn it sideways for the biggest view

## Tweak the feel
Everything you'd want to tune is a named constant at the top of the `<script>` in `index.html`:

| Constant | What it does |
| --- | --- |
| `GRAVITY` / `JUMP_VELOCITY` | How heavy Dex feels and how high he jumps |
| `FALL_GRAVITY` / `SHORT_HOP_GRAVITY` | How snappy the fall is, and how small a quick tap's hop is |
| `SQUASH_AMOUNT`, `SHAKE_STRENGTH`, `HIT_STOP_TIME`... | The "juice": squash and stretch, screen shake, the freeze on impact |
| `SOUND_VOLUME` | How loud the beeps are |
| `START_SPEED` / `SPEED_INCREASE` / `MAX_SPEED` | How fast the world scrolls and how quickly it speeds up |
| `SPAWN_MIN_TIME` / `SPAWN_MAX_TIME` | How often obstacles appear |
| `CRYSTAL_CHANCE` | How many obstacles are crystals instead of pillars |
| `COLORS` | The whole palette |
| `DEX_LINES` / `DEX_GAME_OVER_LINES` | What Dex says on the start and game over screens |
| `HERO_RUN_1`, `HERO_JUMP`, ... | Dex's pixel art, drawn as letter grids |

## How it was built
The [learning guide](docs/README.md) explains every checkpoint step by step, and how to go back to any of them.

## Credits
Font: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) by CodeMan38, SIL Open Font License 1.1 (embedded in `index.html`).

![Gameplay](docs/images/preview-gameplay.png)
