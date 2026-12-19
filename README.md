<img src="xo-runner-banner.svg" width="100%" alt="A tiny pink runner runs across a plum landscape, hopping over blocks while the hills scroll past" />

*She runs, the ground keeps moving, and she hops over what comes.*

# FEBRONIA RUN

A tiny pink runner in the browser: **[febronia404.github.io/xo-runner](https://febronia404.github.io/xo-runner/)**. It sits at the top of my GitHub profile, running by itself.

## What it is

A pixel character runs across a plum landscape while X and O tiles slide in from the right. She jumps over them, the ground gets faster the longer she lasts, and the run ends when she hits one.

The version on my profile runs itself: open the page with `?auto=1` and she jumps on her own, so the banner keeps moving without anyone touching it.

It is playable too. **Space**, **↑** or **W** to jump, **R** to restart, and a tap on a phone. The best score stays in the browser.

## How it's built

One file, `index.html`: canvas 2D, no libraries, no build step, no image files. The character is a pixel grid drawn from a small character map, the hills and stars come from a fixed seed, and the page loads nothing but itself.

## Run it

Open `index.html`, or the live link above. Add `?auto=1` for the self-running version.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | the whole game |
| `xo-runner-banner.svg` | the banner at the top of this page |
