---
layout: post
title: Word Search
date: 2026-12-11 22:52:42
excerpt: 🔎 [Word Search](/posts/word-search) is a letter-grid puzzle where you find every hidden word.
categories: word search puzzle game web react typescript
image: https://remarkablegames.org/word-search/cover.jpeg
---

🔎 **Word Search** is a classic letter-grid puzzle. Choose a difficulty, scan the board, and find every hidden word.

<iframe src="https://remarkablegames.org/word-search/" title="Word Search" frameBorder="0" width="100%" height="960" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/word-searches)
- [itch.io](https://remarkablegames.itch.io/word-search)
- [remarkablegames](https://remarkablegames.org/word-search/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/word-search/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/word-search/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/word-search/releases/latest/download/linux.zip)

## How to Play

- Choose **Easy**, **Normal**, or **Hard**
- Select the first and last letter of a hidden word
- Words run across, down, or diagonally
- After selecting the first letter, hover over another letter, drag across the grid, or use the arrow keys to preview the chain before selecting the last letter
  - Press `Enter` or `Space` to select a letter
  - Press `Escape` to cancel a selection
- Found words are crossed off the list, and the puzzle is complete when every word is found

## Features

- Three difficulties:
  - **Easy**: 8×8 grid, 6 words, across and down only
  - **Normal**: 10×10 grid, 8 words, all eight directions
  - **Hard**: 12×12 grid, 10 words, all eight directions
- One 285-word pool of 3–8 letter words shared by every difficulty
- Live chain previews for hover, drag, and keyboard selections
- Found words highlighted in the grid and checked off the list
- A completion timer that shows upon finish
- Responsive layout with dark mode support
- Mouse, touch, and keyboard controls
- Synthesized sound effects

## Credits

- Sound effects from [websfx](https://github.com/remarkablemark/websfx)

## Background

I wanted to build a word search that feels natural whether you're using a mouse, a finger, or a keyboard. The game is built from [vite-react-tailwind-template](https://github.com/remarkablegames/vite-react-tailwind-template).

Every puzzle comes from the same 285-word pool. The generator places the longest words first and retries up to 20 times if a layout doesn't fit, so each board is solvable. **Easy** keeps words horizontal and vertical. **Normal** and **Hard** open up all eight directions.

Selecting the first letter creates an anchor, and hovering, dragging, or moving keyboard focus previews the same straight-line selection. Your completion time appears when you find the last word.

Check out the source code on [GitHub](https://github.com/remarkablegames/word-search) and give the game a play!
