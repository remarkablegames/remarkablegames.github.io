---
layout: post
title: Tower Stack
date: 2026-12-10 19:06:47
excerpt: 🧱 [Tower Stack](/posts/tower-stack) is a block-stacking game about timing your drops and building the tallest tower.
categories: phaser arcade stacking game web 2d singleplayer typescript
image: https://remarkablegames.org/tower-stack/cover.jpeg
---

🧱 **Tower Stack** is a game where perfect drops keep your tower wide and every miss makes the next drop harder.

<iframe src="https://remarkablegames.org/tower-stack/" title="Tower Stack" frameBorder="0" width="540" height="720" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/tower-stack)
- [itch.io](https://remarkablegames.itch.io/tower-stack)
- [remarkablegames](https://remarkablegames.org/tower-stack/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/tower-stack/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/tower-stack/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/tower-stack/releases/latest/download/linux.zip)

## How to Play

- Tap, click, or press `Space` or `Enter` to drop the moving block
- Land a perfect drop to keep your tower wide and build a **PERFECT ×N** streak
- Miss the center and the overhang is trimmed away, narrowing the next platform
- The run ends when the overlap is too small to stack another block
- Your best score is saved between sessions

## Features

- One-button block stacking with pointer and keyboard controls
- Perfect drops that restore width and grow a visible streak
- A pace that grows as your tower climbs
- A camera that follows the tower upward
- A looping day, dusk, night, and dawn sky with stars and a sun/moon
- Squash animations, falling trims, sparkles, screen shake, and sound effects
- Wavedash leaderboard and achievements and your best score is saved

## Credits

- Music: [Coral Coastline](https://pixabay.com/music/reggae-coral-coastline-367758/)
- Font: [Figtree](https://fonts.google.com/specimen/Figtree)

## Background

**Tower Stack** is built around a single input. Each block slides back and forth above the tower, and you decide when to drop it. The closer it lands to the block below, the more of its width you keep.

A perfect drop lands within four pixels of the tower center, restores four pixels of width, and increases your streak. That means accurate play can undo earlier mistakes. Misses trim the overhang and narrow the next platform, making the game easy to understand but challenging to play cleanly.

The pace starts at 200 pixels per second and increases by 8 per floor, up to 800 pixels per second. The early floors warm you up; the later floors ask you to anticipate the block's movement instead of reacting at the last moment.

The backdrop cycles through day, dusk, night, and dawn every 12 floors. Sky colors, horizon glow, stars, and the sun or moon are interpolated between phases, so the tower transitions into a new time of day rather than jumping between palettes.

I built **Tower Stack** with [phaser-template]({% post_url 2018/2018-01-20-phaser-template %}) and [phaser-jsx]({% post_url 2024/2024-01-08-phaser-jsx %}). The game runs in a fixed 540×720 portrait stage that scales to fit the screen. The UI is rendered with `phaser-jsx`, while the tower, blocks, sky, and effects use Phaser game objects. Background music loads after the game starts so it doesn't block play, and the sound effects are synthesized with the Web Audio API.

Best scores are stored in localStorage. On Wavedash, your best score is submitted to the leaderboard, and you can unlock achievements for perfect streaks and score milestones.

Check out the source code on [GitHub](https://github.com/remarkablegames/tower-stack) and give the game a play!
