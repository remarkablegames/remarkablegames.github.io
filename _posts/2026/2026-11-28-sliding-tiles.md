---
layout: post
title: Sliding Tiles
date: 2026-11-28 23:20:57
excerpt: 🧩 [Sliding Tiles](/posts/sliding-tiles) is a puzzle game where you slide tiles to solve the picture. Pick a board size, race the clock, and aim for the fewest moves.
categories: phaser puzzle sliding tiles game web 2d typescript
image: https://remarkablegames.org/sliding-tiles/cover.jpeg
---

🧩 **Sliding Tiles** is a puzzle game where you slide tiles to solve the picture. Pick a board size, race the clock, and aim for the fewest moves.

<iframe src="https://remarkablegames.org/sliding-tiles/" title="Sliding Tiles" frameBorder="0" width="450" height="800" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/sliding-tiles)
- [itch.io](https://remarkablegames.itch.io/sliding-tiles)
- [remarkablegames](https://remarkablegames.org/sliding-tiles/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/sliding-tiles/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/sliding-tiles/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/sliding-tiles/releases/latest/download/linux.zip)

## How to Play

- Choose a 3×3, 4×4, or 5×5 board
- Tap or click a tile beside the gap, or use arrow keys / WASD to slide tiles
- Press **Hint** (or `H`) to peek at the finished photo
- Solve the photo in the fastest time and with the fewest moves

## Features

- Three board sizes: 3×3, 4×4, and 5×5
- Slide tiles by tapping, clicking, or using arrow keys / WASD
- Hint button (press `H`) to peek at the finished photo
- Timer and move counter for every run
- Best time and moves per board size saved in your browser
- New random photo puzzle each game from Lorem Picsum
- Dark and light mode that defaults to your system preference
- Sound effects with mute button
- Fallback puzzle when offline or an image fails to load

## Credits

- Photos from [Lorem Picsum](https://picsum.photos/)
- Sound effects from [websfx](https://github.com/remarkablemark/websfx)

## Background

I bootstrapped the game from [phaser-template]({% post_url 2018/2018-01-20-phaser-template %}) with [phaser-jsx]({% post_url 2024/2024-01-08-phaser-jsx %}) as the UI library. Best times and move counts are persisted to localStorage, and each game loads a unique photo from [Lorem Picsum](https://picsum.photos/) with a numbered-tile fallback for offline play.

The game supports touch, mouse, and keyboard input, has light/dark theme support, and includes sound effects with a mute button.

Check out the source code on [GitHub](https://github.com/remarkablegames/sliding-tiles) and give the game a play!
