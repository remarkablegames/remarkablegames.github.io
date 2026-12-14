---
layout: post
title: Bubble Shooter
date: 2026-12-14 11:38:08
excerpt: 🫧 [Bubble Shooter](/posts/bubble-shooter) is a bubble-matching puzzle game. Aim, shoot, and match colored bubbles to clear the board.
categories: bubble shooter game phaser javascript web
image: https://remarkablegames.org/bubble-shooter/cover.jpeg
---

🫧 **Bubble Shooter** is a bubble-matching puzzle game. Aim the cannon, shoot, and match three or more bubbles of the same color to pop them. Clear the board before the bubbles cross the line.

<iframe src="https://remarkablegames.org/bubble-shooter/" title="Bubble Shooter" frameBorder="0" width="100%" height="518" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/bubble-shooter-pop)
- [itch.io](https://remarkablegames.itch.io/bubble-shooter)
- [remarkablegames](https://remarkablegames.org/bubble-shooter/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/bubble-shooter/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/bubble-shooter/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/bubble-shooter/releases/latest/download/linux.zip)

<iframe width="560" height="315" src="https://www.youtube.com/embed/1MEMt3oeVVA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## How to Play

- Select difficulty: **Easy**, **Normal**, or **Hard**
- Aim the cannon (move/drag), click/release to shoot
- Match 3+ same-color bubbles to pop them; floating bubbles after a pop drop for bonus points
- Clear the board to win; don't let bubbles cross the red line

## Features

- 3 difficulty modes:
  - **Easy**: 5 starting rows, 5 colors, new row every 12 shots
  - **Normal**: 5 starting rows, 6 colors, new row every 8 shots
  - **Hard**: 6 starting rows, 6 colors, new row every 6 shots
- Hex-grid board starting with 5 rows and 6 bubble colors
- Dotted aiming guide, wall bounces, landing-spot preview; grid-snapped shots with wall reflections
- Next-bubble preview; every bubble color can make a match
- Per-difficulty high scores saved to localStorage
- Tropical underwater visuals with procedural bubble textures and 2× render resolution

## Credits

### Music

- [Monday Marimba by faespencer](https://pixabay.com/music/solo-instruments-monday-marimba-194523/)

### Sounds

- [Brass fanfare with timpani and winchimes, reverberated by u_ss015dykrt](https://pixabay.com/sound-effects/musical-brass-fanfare-with-timpani-and-winchimes-reverberated-146260/)
- [Bubble Pop by DRAGON-STUDIO](https://pixabay.com/sound-effects/film-special-effects-bubble-pop-406640/)
- [Computer Mouse Click by Universfield](https://pixabay.com/sound-effects/film-special-effects-computer-mouse-click-290204/)
- [Game Over Orchestral Stinger - Cartoon Defeat by TommasoMotteran](https://pixabay.com/sound-effects/musical-game-over-orchestral-stinger-cartoon-defeat-546515/)
- [Mouse click by MatthewVakaliuk73627](https://sound-effects/film-special-effects-mouse-click-290204/)
- [Pop by DRAGON-STUDIO](https://pixabay.com/sound-effects/film-special-effects-pop-402324/)
- [Pop by SoundReality](https://pixabay.com/sound-effects/film-special-effects-pop-423717/)
- [water drop by blukotek (Freesound)](https://pixabay.com/sound-effects/nature-water-drop-85731/)

## Background

Built with [phaser-template]({% post_url 2018/2018-01-20-phaser-template %}) and [phaser-jsx]({% post_url 2024/2024-01-08-phaser-jsx %}), the game features procedurally generated bubble textures, a hexagonal grid, wall bounces, and rows that drop after a set number of shots. There are three difficulty settings and high scores are saved in localStorage.

Check out the source code on [GitHub](https://github.com/remarkablegames/bubble-shooter) and give the game a play!
