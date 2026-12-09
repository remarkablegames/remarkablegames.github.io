---
layout: post
title: Mirror Laser
date: 2026-12-08 21:28:13
excerpt: 💡 [Mirror Laser](/posts/mirror-laser) is a grid-based puzzle game where you rotate mirrors to guide a beam to its target.
categories: puzzle game logic phaser javascript web
image: https://remarkablegames.org/mirror-laser/cover.jpeg
---

💡 **Mirror Laser** is a grid-based puzzle game where you rotate mirrors to guide a beam to its target.

<iframe src="https://remarkablegames.org/mirror-laser/" title="Mirror Laser" frameBorder="0" width="100%" height="518" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/mirror-laser)
- [itch.io](https://remarkablegames.itch.io/mirror-laser)
- [remarkablegames](https://remarkablegames.org/mirror-laser/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/mirror-laser/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/mirror-laser/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/mirror-laser/releases/latest/download/linux.zip)

<iframe width="560" height="315" src="https://www.youtube.com/embed/CMKm4zgg_D4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## How to Play

The goal is to get every green core charged with a laser.

- **Blue mirrors** rotate 90° when clicked or tapped.
- **Purple splitters** split the beam in two (straight and to the side).
- **Gold mirrors** are fixed and cannot be rotated.
- **Red hazards** end the level on beam contact.
- **Walls** block the beam.
- **Green cores** absorb the beam.

## Controls

| Input                            | Action                                         |
| -------------------------------- | ---------------------------------------------- |
| Click / tap a mirror or splitter | Rotate it 90°                                  |
| `R`, **Reset**, or **Retry**     | Reset the level or retry after a hazard strike |
| `L` or **Levels**                | Open or close level select                     |
| `N` or **Next Level**            | Advance from the win screen                    |
| `Esc`                            | Close level select                             |
| **Replay**                       | Restart the current level from the win screen  |

## Features

- 10 handcrafted levels.
- Ambient background music and sound effects.
- Progress is saved in the browser.

## Credits

- [Sci-Fi Music](https://alkakrab.itch.io/free-sci-fi-music-2) by alkakrab
- [Pixel Combat](https://heltonyan.itch.io/pixelcombat) by Helton Yan & Beto Bezerra
- [Sound Effects](https://shapeforms.itch.io/shapeforms-audio-free-sfx) by Shapeforms
- [Inter](https://fonts.google.com/specimen/Inter) and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono)

## Background

I wanted to make a mirror-and-laser grid puzzle. A laser starts at one edge of the grid and travels in a straight line until it hits a mirror, wall, or target. The player rotates or moves mirrors to guide the beam to the target.

For example, a laser might enter from the left while the target is near the top. A `/` mirror turns a beam traveling to the right upward, while a `\` mirror turns it downward. The challenge is to arrange the mirrors so the beam reaches the target without getting blocked or sent the wrong way.

I built a prototype using [phaser-template]({% post_url 2018/2018-01-20-phaser-template %}) and [phaser-jsx]({% post_url 2024/2024-01-08-phaser-jsx %}). It lets players:

1. View a grid with a laser emitter, a target, and several mirrors.
2. Click or tap a mirror to rotate it.
3. See the laser's path update after each change.
4. Solve the puzzle by guiding the beam to the target.

I later made the game more challenging by adding multiple targets, walls, beam-splitting mirrors, and hazards. I left out features such as limited moves and the ability to place mirrors to keep the scope manageable.

Check out the source code on [GitHub](https://github.com/remarkablegames/mirror-laser).
