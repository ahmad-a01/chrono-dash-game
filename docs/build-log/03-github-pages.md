# Checkpoint 3: Playable on the web

Checkpoint branch: `checkpoint-03` · Commit: [298407f](https://github.com/ahmad-a01/chrono-dash-game/commit/298407f)

The game now lives on GitHub and is published at **https://ahmad-a01.github.io/chrono-dash-game/**, so it can be played on any phone without copying files around.

## What changed

| File | What it does |
| --- | --- |
| `index.html` | The game, at the top of the repo so GitHub Pages serves it as the home page. |
| `README.md` | The repo's front page: how to play and which knobs to tweak. |
| `.nojekyll` | An empty file that tells GitHub Pages to publish files as they are. |
| `docs/` | This learning guide. |

## Decisions and reasoning

### GitHub Pages, straight from `main`

The game is plain HTML with no build step, so Pages can publish the repo exactly as it is. Settings → Pages → "Deploy from a branch", `main`, `/ (root)`. Every change merged into `main` goes live a minute later.

### Why the first visit was a 404

Pages was switched on *after* the last push, and it only builds when something new arrives. Pushing one small commit (`.nojekyll`) kicked off the first build.

## Concepts

### Git, in one line each

- A **commit** is a saved snapshot of the files, with a message saying what changed.
- A **branch** is a separate line of commits where you can try things without touching `main`.
- A **pull request** asks to bring a branch's changes into `main`, with a page to review them first.
- A **checkpoint branch**, like `checkpoint-03`, is a branch nobody works on, kept as a frozen copy of one version.

### Jekyll and `.nojekyll`

By default Pages runs a tool called Jekyll that turns Markdown into websites. We don't need it, and it can skip some files, so `.nojekyll` turns it off.

## Try it yourself

1. On your phone, open the link, then use Share → **Add to Home Screen**. It opens full screen like an app.
2. On GitHub, click the **Actions** tab and find the "pages build and deployment" runs. Each one is a publish.
3. In the repo's branch menu, pick `checkpoint-03`, then **Code → Download ZIP**. That's exactly this version.
