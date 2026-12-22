# Building Chrono Dash: the learning guide

These docs explain what was built at each checkpoint, why it was built that way, and how to explore it yourself. They're written for a designer learning to read and change code, not for an engineer.

## How to use this

1. Open the checkpoint's page below alongside its commit or pull request on GitHub.
2. Read "What changed" first, then follow the "Try it yourself" steps.
3. The "Concepts" sections explain one new idea at a time. Each idea is explained only once, in the checkpoint where it first appears.

## Checkpoints

| # | Checkpoint | Guide | Checkpoint branch | Status |
| --- | --- | --- | --- | --- |
| 1 | The playable core | [01-playable-core.md](build-log/01-playable-core.md) | `checkpoint-02` (shared with 2) | Done |
| 2 | Retro look and Dex | [02-retro-look-and-dex.md](build-log/02-retro-look-and-dex.md) | `checkpoint-02` | Done |
| 3 | Playable on the web | [03-github-pages.md](build-log/03-github-pages.md) | `checkpoint-03` | Done |
| 4 | Game feel | [04-game-feel.md](build-log/04-game-feel.md) | `checkpoint-04` | Done |
| 5 | Three runners, bats, gems and music | [05-runners-bats-gems-music.md](build-log/05-runners-bats-gems-music.md) | `checkpoint-05` | Done |
| 6 | Harder over time, and new worlds | [06-ramp-and-worlds.md](build-log/06-ramp-and-worlds.md) | `checkpoint-06` | Done |
| 7 | Choose your runner | [07-choose-your-runner.md](build-log/07-choose-your-runner.md) | `checkpoint-07` | Done |
| 8 | Welcome screen, and cards only the first time | [08-welcome-and-first-time-cards.md](build-log/08-welcome-and-first-time-cards.md) | `checkpoint-08` | Done |
| 9 | Special abilities | [09-special-abilities.md](build-log/09-special-abilities.md) | `checkpoint-09` | Done |

## Checkpoints: how to go back

Every finished checkpoint is saved on GitHub as its own **checkpoint branch**, like `checkpoint-03`. It's a copy of the game exactly as it was at that moment. Nobody works on these branches, so they stay frozen.

From checkpoint 4 on, each checkpoint arrives as its own **pull request** (PR): a proposed change you can read, try and approve before it reaches the live game. Nothing goes live until you merge it.

**To play an old version:** on the repo's GitHub page, open the branch menu (it says `main`), pick a checkpoint such as `checkpoint-03`, then click **Code → Download ZIP** and open its `index.html`.

**To undo a checkpoint you don't like:** open its merged pull request on GitHub and click **Revert**. GitHub makes a new pull request that takes the change back out, and merging it puts the live game back how it was. Nothing is deleted, so you can always change your mind again.

**Or just ask Claude:** "go back to checkpoint 3" or "undo the screen shake from checkpoint 4" works too.

## A map of the code

The whole game is one file, `index.html`, read from top to bottom:

```
index.html
├── <style>            Page colors, the embedded pixel font, the phone "rotate" hint.
└── <script>
    ├── TUNING KNOBS   Every number that controls the feel, including how fast it gets harder.
    ├── WORLDS         Twilight Ruins, Ember Canyon, Frost Peaks: colors, hills, weather, music key.
    ├── THE RUNNERS    Dex, Liz and Sven: pixel art, colors and lines. Plus bat and gem art.
    ├── SETUP          The little 320 x 180 screen, sprites, stars and hills.
    ├── SAVING         Best score, sound setting and runner in the browser (localStorage).
    ├── SCALING        Fits the game to any screen at 16:9.
    ├── SOUND EFFECTS  Synthesized chiptune beeps, and the mute button.
    ├── MUSIC          The background loop, written as notes in code.
    ├── INPUT          Tap, click, Space or Up arrow. Hold to jump higher. Arrows pick a runner.
    ├── ABILITIES      Slow Time, Gem Magnet and Smash, with their timers.
    ├── OBSTACLES      Pillars, crystals and bats (plus gems), spaced so every gap is fair.
    ├── PARTICLES      Dust and sparks.
    ├── UPDATE         Moves everything forward a tiny step in time.
    ├── DRAW           Paints sky, hills, ground, obstacles, Dex and the text.
    └── GAME LOOP      Runs update + draw once per screen refresh.
```

Other files:

```
README.md            The front page of the repo.
.nojekyll            Tells GitHub Pages to publish the files as they are.
CLAUDE.md            Working rules for Claude, so every session documents and checkpoints the same way.
docs/                You are here.
docs/images/         Screenshots used in the docs.
```
