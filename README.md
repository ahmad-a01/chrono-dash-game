# Chrono Dash Game
An endless running game with a retro theme.

![Start screen](docs/images/preview-start-screen.png)

Run as **Dex**, a small time-bending hero with a glowing staff, through a purple pixel-art night world. Jump the stone pillars and time crystals, and see how far you get. It's made for phones first and works on desktop too.

## Play
Open `index.html` in any browser. You don't need to install or build anything.

- **Jump:** tap the screen, click, or press Space or the up arrow
- On a phone, turn it sideways for the biggest view

## Tweak the feel
Everything you'd want to tune is a named constant at the top of the `<script>` in `index.html`:

| Constant | What it does |
| --- | --- |
| `GRAVITY` / `JUMP_VELOCITY` | How heavy Dex feels and how high he jumps |
| `START_SPEED` / `SPEED_INCREASE` / `MAX_SPEED` | How fast the world scrolls and how quickly it speeds up |
| `SPAWN_MIN_TIME` / `SPAWN_MAX_TIME` | How often obstacles appear |
| `CRYSTAL_CHANCE` | How many obstacles are crystals instead of pillars |
| `COLORS` | The whole palette |
| `DEX_LINES` | Dex's start-screen one-liners |
| `HERO_RUN_1`, `HERO_JUMP`, ... | Dex's pixel art, drawn as letter grids |

## Credits
Font: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) by CodeMan38, SIL Open Font License 1.1 (embedded in `index.html`).

![Gameplay](docs/images/preview-gameplay.png)
