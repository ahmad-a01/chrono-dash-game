# Chrono Dash Game
An endless running game with a retro theme.

![Choose your runner](docs/images/09-cards-with-abilities.png)

Pick a runner (calm **Dex**, bubbly **Liz** or fierce, odd **Sven**) and dash through a purple pixel-art night world. Jump the stone pillars and time crystals, stay low under the time bats, and grab gems for bonus points. The longer you last, the harder it gets, and the world changes from Twilight Ruins to Ember Canyon to Frost Peaks. It's made for phones first and works on desktop too.

## Play
Open `index.html` in any browser. You don't need to install or build anything.

- **Jump:** tap the screen, click, or press Space or the up arrow. Tap for a small hop, hold to jump higher.
- **Special ability:** tap the button in the bottom left, or press X or the down arrow. It recharges after each use.
  - **Dex, Slow Time:** the world runs at half speed for 3 seconds.
  - **Liz, Gem Magnet:** pulls in nearby gems for 6 seconds, and they count double.
  - **Sven, Smash:** breaks the next obstacle he runs into within 3 seconds.
- **Pick a runner:** the first time you play, a welcome screen leads to three cards. Tap one, or use Left / Right and Enter. Your runner is remembered after that. Tap SWITCH RUNNER on the start or game over screen to change.
- **Sound and music:** tap the speaker in the top left, or press M
- On a phone, turn it sideways for the biggest view

## Tweak the feel
Everything you'd want to tune is a named constant at the top of the `<script>` in `index.html`:

| Constant | What it does |
| --- | --- |
| `GRAVITY` / `JUMP_VELOCITY` | How heavy Dex feels and how high he jumps |
| `FALL_GRAVITY` / `SHORT_HOP_GRAVITY` | How snappy the fall is, and how small a quick tap's hop is |
| `SQUASH_AMOUNT`, `SHAKE_STRENGTH`, `HIT_STOP_TIME`... | The "juice": squash and stretch, screen shake, the freeze on impact |
| `SOUND_VOLUME` / `MUSIC_VOLUME` | Sound effect and music loudness |
| `RAMP_SCORE` / `GAP_SHRINK` / `CLUSTER_CHANCE`... | How quickly it gets harder, and how much closer obstacles get |
| `WORLDS` | Each world's colors, hills, weather, music key and tempo, and the score it starts at |
| `BAT_START_SCORE` / `BAT_CHANCE` | When bats start showing up, and how often |
| `GEM_POINTS`, `GEM_ROW_EVERY`... | What gems are worth and how often they appear |
| `START_SPEED` / `SPEED_INCREASE` / `MAX_SPEED` | How fast the world scrolls and how quickly it speeds up |
| `SPAWN_MIN_TIME` / `SPAWN_MAX_TIME` | How often obstacles appear |
| `CRYSTAL_CHANCE` | How many obstacles are crystals instead of pillars |
| `SLOW_...`, `MAGNET_...`, `SMASH_...` | Each runner's ability: how long it lasts, how strong it is, and how long it takes to recharge |
| `COLORS` | The whole palette |
| `RUNNERS` | Each runner's pixel art, colors, what they say, and their ability |

## How it was built
The [learning guide](docs/README.md) explains every checkpoint step by step, and how to go back to any of them.

## Credits
Font: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) by CodeMan38, SIL Open Font License 1.1 (embedded in `index.html`).

![Gameplay](docs/images/09-dex-slow-time.png)
