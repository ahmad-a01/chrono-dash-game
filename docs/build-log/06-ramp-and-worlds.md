# Checkpoint 6: Harder over time, and new worlds

Checkpoint branch: `checkpoint-06` · Pull request: [#3](https://github.com/ahmad-a01/chrono-dash-game/pull/3)

A run now has a shape. It starts gentle, then tightens up: new obstacle types appear, gaps get shorter, gems move to harder spots, and when you're really flying, the whole world changes around you, music included.

![Arriving in Ember Canyon](../images/06-ember-canyon.png)

## What changed

| Part of `index.html` | What it does |
| --- | --- |
| `RAMP_SCORE`, `difficulty()` | A single number from 0 to 1 that says how far into the run you are. Lots of things scale with it. |
| `GAP_SHRINK` | At full difficulty, the wait between obstacles is 45% shorter. |
| `TALL_PILLAR_SCORE` | From 300 points, 4-brick pillars appear. A tap won't clear them, so you have to hold. |
| `CLUSTER_SCORE`, `CLUSTER_CHANCE` | From 500 points, two ground obstacles sometimes come close together. One long jump clears both. |
| `BAT_PAIR_SCORE` | From 800 points, bats sometimes fly in pairs. |
| `spawnObstacle()`, `makeGroundObstacle()`, `makeBat()` | Each spawn is now a "wave" of one or two obstacles. |
| `placeGemsFor()` | Decides where a wave's gems go, with harder spots more likely as difficulty rises. |
| `RARE_GEM_POINTS`, `rareGemSprite` | Pink rare gems worth 25, floating high where only a full held jump reaches. |
| `GEM_ARC_SCORE`, `FLOATING_ROW_SCORE` | Gems in an arc over obstacles, and rows that float at hop height. Rows also come more often. |
| `WORLDS`, `setWorld()` | Three worlds, each with its own colors, hills, weather and music. |
| `updateWeather()` | Rising embers in Ember Canyon and falling snow in Frost Peaks. |
| `world().music` | Each world plays the tune in a new key and at a new tempo. |
| World banner and game over | The world's name appears when you arrive, and the game over screen says how far you got. |

| Frost Peaks | Game over |
| --- | --- |
| ![Snow, bats and a floating row of gems in Frost Peaks](../images/06-frost-peaks.png) | ![Game over, showing the world reached](../images/06-game-over.png) |

## The run, at a glance

| Score | What starts happening |
| --- | --- |
| 0 | Twilight Ruins. Pillars and crystals, wide gaps. |
| 150 | Time bats. |
| 300 | Tall pillars: hold to clear them. |
| 400 | Gem arcs over obstacles. |
| 500 | Obstacle pairs. |
| 600 | High rare gems. |
| 700 | Floating gem rows. |
| 800 | Bat pairs. |
| 1,200 | **Ember Canyon.** Faster music in a new key. |
| 1,500 | Full difficulty: the shortest gaps. |
| 2,600 | **Frost Peaks.** Faster again. |

## Decisions and reasoning

### Hard, but never impossible

Every time the game shortens a gap, it still checks the same rule as before: the next wave never arrives before you could land from a full jump over the last one. Pairs are kept to 24 pixels high so one long jump always clears both. An automatic tester played all the way to Frost Peaks at top speed without a single crash. So when you crash, it's on you, not on the game.

### New things arrive one at a time

Each new obstacle or gem type has its own starting score, spaced about 100 to 300 points apart. You get a moment to learn each one before the next shows up. This is called *pacing*, and it's why the list above reads like a little lesson plan.

### Gems as a dare

The harder gem spots are optional. A rare gem high above a tall pillar asks "do you trust your timing?" It's worth 2.5 times a normal gem, so chasing them is a real risk-and-reward choice.

### Worlds are just data

A world doesn't contain any special code. It's a list of colors, hill shapes, a weather type and music settings. `setWorld()` copies the new colors over the base colors, and everything that's drawn simply uses whatever the current colors are.

### The music changes key, not tune

Moving the same melody up 5 notes and speeding it up feels like a new level without losing the game's identity. The arpeggio also plays the chord notes in a different order in each world.

## Concepts

### One difficulty number

Instead of many separate timers, `difficulty()` turns your score into a number between 0 and 1. Other values are then written as "start value, adjusted by difficulty", for example:

```js
const wait = randomBetween(SPAWN_MIN_TIME, SPAWN_MAX_TIME) * (1 - GAP_SHRINK * d);
```

At `d = 0` the wait is normal. At `d = 1` it's 45% shorter. This is the same idea as an interpolated property in a prototype: one slider drives many things.

### Overriding a palette

```js
Object.assign(COLORS, BASE_COLORS, WORLDS[index].colors);
```

This copies the base colors into `COLORS` first, then lays the world's own colors on top. It's like a Figma variable mode: same variable names, different values per mode.

### Transposing

In music, moving every note up or down by the same amount is *transposing*. With MIDI numbers it's just addition: `note + transpose`. Ember Canyon adds 5, which moves the tune from A minor to D minor. Frost Peaks adds 7, which gives E minor.

## Try it yourself

1. **See the worlds sooner:** set Ember Canyon's `score` to `100` and Frost Peaks' `score` to `200` in `WORLDS`.
2. **Make your own world:** copy the Frost Peaks entry, give it a name and a `score` of `4000`, and change its colors. Hills take `[step width, lowest, highest, bumpiness]`. Try `[2, 10, 70, 40]` for spiky chaos.
3. **Tune the ramp:** set `RAMP_SCORE` to `600` for a brutal run, or `4000` for a slow build.
4. **Change a world's music:** set Ember Canyon's `transpose` to `-3` and its `bpm` to `80` for something moody.

Note: the music tempo used to be one number, `MUSIC_BPM`, which checkpoint 5's guide mentions. It now lives in each world's `music.bpm`.
