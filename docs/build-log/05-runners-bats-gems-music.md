# Checkpoint 5: Three runners, bats, gems and music

Checkpoint branch: `checkpoint-05` (made after merge) · Pull request: [#2](https://github.com/ahmad-a01/chrono-dash-game/pull/2)

Version 3 gives you a choice of runner, a new kind of danger, something to collect, and a soundtrack.

- **Three runners.** Calm, confident **Dex**. Bubbly, light-blue **Liz**. Fierce, orange, slightly strange **Sven**. Each one has their own pixel art, tagline and lines. Pick with the arrows on the start screen.
- **Time bats** fly at head height. Jumping into them ends the run, so stay on the ground and let them pass.
- **Gems** are worth 10 points each. Some float above obstacles (jump for them), some sit under bats (stay down for them), and some come in little rows on the ground.
- **Background music**: an original chiptune loop that's calm on the menu and builds up as you run.

| Picking a runner | Bats and gems |
| --- | --- |
| ![Liz on the start screen](../images/05-pick-liz.png) | ![A bat overhead while Liz grabs a gem](../images/05-bat-and-gems.png) |

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `RUNNERS` | A list of the three runners. Each one has a `name`, `tagline`, `color`, `palette`, `top` (pixel art), `lines` and `gameOverLines`. |
| `LEGS_RUN_1`, `LEGS_RUN_2`, `LEGS_JUMP` | Leg poses that all the runners share. |
| `changeRunner()`, `drawRunnerPicker()`, `drawArrow()` | The picker: arrows either side of the runner, their name, and dots showing which one you're on. Your pick is saved. |
| `RUNNERS_BUTTON`, `goToStartScreen()` | "CHANGE RUNNER" on the game over screen. |
| `BAT_*`, `BAT_WINGS_UP` / `BAT_WINGS_DOWN` | The time bat: when it appears, how high it flies, and its two flapping frames. |
| `spawnObstacle()` | Now picks a pillar, a crystal or (past 150 points) a bat, and sometimes adds a gem to go with it. |
| `trySpawnGemRow()` | Rows of gems on empty stretches of ground. |
| Collision in `update()` | Boxes are now checked top *and* bottom, so something in the air can miss you when you're on the ground. |
| `GEM_*`, `drawGem()`, `drawGemCount()`, `spawnSparkle()` | Gems: placement, the counter in the top left, and the sparkle when you grab one. |
| MUSIC section | The background loop: chords, bass, arpeggio, hi-hats and melody. |
| `toGamePixels()`, `inside()` | One shared way to check what a tap landed on. |

![Game over, with the gem count and the CHANGE RUNNER button](../images/05-game-over.png)

## Decisions and reasoning

### Original characters, inspired by a mood

Liz and Sven started from a mood rather than a model. Liz is a bubbly, light-blue, female runner, and Sven is fierce, orange and odd. Both have their own silhouettes and gear (Liz: a silver bob and a star wand; Sven: spiky hair, a beard and a hammer called Gerald), and their own lines. Neither copies the look, weapons or catchphrases of existing characters.

### Same body, different look

All three runners share the same size, hitbox and jump, so the choice is about style and personality, not difficulty. That keeps the game fair and makes the best score mean the same thing for everyone. Giving each runner a small perk (Liz jumps a bit higher, Sven is heavier) is an easy next step if you want it.

### Bats are always fair

A bat flies 8 pixels above a standing runner's head, so standing still is always safe. Even the smallest hop reaches it, though, so jumping is never safe. Bats follow the same spacing rule as ground obstacles: after you jump something, you always land before a bat arrives. They only start at 150 points, so the first seconds stay simple.

### Gems that teach the controls

Where gems go is a quiet hint. A gem above a pillar says *jump*, a gem under a bat says *stay down*, and a row on the ground says *keep running*. Each gem is worth 10 points, so grabbing them is a real choice between playing it safe and chasing score.

### Music that builds

The menu plays just bass and a soft arpeggio. Hi-hat ticks join in when you start running, and the melody arrives once the world is moving fast (`MUSIC_LEAD_SPEED`). The loop stays calm, while the tension in the chords and the rising energy keep you leaning in.

## Concepts

### Data-driven design

Instead of writing "if Dex... else if Liz...", each runner is just **data** in the `RUNNERS` list, and the code reads whichever one is picked through `runner()`. A fourth runner means adding one more entry to that list, without touching any game logic. It's the same idea as Figma component variants: one structure, different properties.

### Collision in two dimensions, properly

Before, every obstacle sat on the ground, so the code only asked "is the runner low enough to touch it?" Bats float, so now it checks all four sides: left, right, top and bottom. Two boxes overlap only if they overlap left-to-right **and** top-to-bottom.

### Chords, arpeggios and MIDI numbers

Music notes in code are often written as **MIDI numbers**: 69 is the A that orchestras tune to, and +12 is the same note an octave higher. A **chord** is a few notes played together. An **arpeggio** plays them one after another, which is how old consoles faked chords with only a few sound channels. The loop's chords are A minor → F → D minor → E. The E chord contains a G♯ that "wants" to return to A, so the loop feels like it's always pulling forward.

### Scheduling sound ahead of time

JavaScript timers aren't precise enough for music, and the beat would wobble. Instead, every 25 ms the game asks the audio system to play any notes due in the next 0.12 seconds, *at exact future times*. The audio system then plays them right on the beat, even if the game hiccups. This "look-ahead scheduler" is how most web music apps work.

### Noise as a drum

A hi-hat is just a very short burst of random static with the low frequencies filtered out, leaving only the "tss". The game makes 0.05 seconds of random noise once and reuses it for every tick.

## Try it yourself

1. **Make a fourth runner.** Copy Sven's entry in `RUNNERS`, rename it, change a few palette colors, and write three lines. It appears in the picker straight away.
2. **Redraw Liz's wand.** In her `top`, the `y` letters are the star. Move them around, or set `y` to a new color in her `palette`.
3. **Change the mood of the music.** Set `MUSIC_BPM` to `130` for something frantic, or `70` for something eerie. Then change the last chord's `notes` from `[52, 56, 59]` to `[52, 55, 59]` (E minor) and hear the pull toward A get weaker.
4. **Make bats arrive sooner.** Set `BAT_START_SCORE` to `0` and `BAT_CHANCE` to `0.6`.
5. **Get greedy.** Set `GEM_POINTS` to `50` and notice how differently you play.
