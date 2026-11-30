---
layout: post
title: Lights Off
date: 2026-11-29 23:13:43
excerpt: 💡 [Lights Off](/posts/lights-off) is a puzzle game about turning every light off in the grid, but each move flips its neighbors.
categories: game puzzle react typescript web lights-off
image: https://remarkablegames.org/lights-off/cover.png
---

💡 **Lights Off** is a puzzle game about turning every light off in the grid, but each move flips its neighbors. This game is inspired by [Lights Out](<https://en.wikipedia.org/wiki/Lights_Out_(game)>).

<iframe src="https://remarkablegames.org/lights-off/" title="Lights Off" frameBorder="0" width="100%" height="720" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/lights-off)
- [itch.io](https://remarkablegames.itch.io/lights-off)
- [remarkablegames](https://remarkablegames.org/lights-off/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/lights-off/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/lights-off/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/lights-off/releases/latest/download/linux.zip)

## How to Play

Click any light to toggle it and its plus-shaped neighbors (up, down, left, right). The goal is to turn off every light in the grid. Each click counts as one move. When all lights are off, you win!

## Features

- 5×5 grid of clickable lights
- Each move toggles the clicked light plus its adjacent neighbors
- Move counter to track your progress
- Win state with a confirmation message
- "New Game" button to start a fresh puzzle
- Light/dark mode support
- Responsive layout for mobile, tablet, and desktop

## Credits

- Sound effects from [websfx](https://github.com/remarkablemark/websfx)

## Background

Since this is a UI puzzle, I built the game from [remarkablegames/vite-react-tailwind-template](https://github.com/remarkablegames/vite-react-tailwind-template).

Each puzzle starts with a solved grid and applies twelve random moves, so every level is guaranteed to be solvable. Clicking a light toggles it and its adjacent neighbors in a plus-shaped pattern, and the game detects when all the lights are off.

Check out the source code on [GitHub](https://github.com/remarkablegames/lights-off) and give the game a play!
