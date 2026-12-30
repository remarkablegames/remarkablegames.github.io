---
layout: post
title: Typing Speed Test
date: 2026-12-29 20:28:58
excerpt: ⌨️ [Typing Speed Test](/posts/typing-speed-test) measures your WPM and accuracy in 15, 30, or 60 seconds. Find your rhythm and beat your personal best.
categories: typing speed test game web react typescript
image: https://remarkablegames.org/typing-speed-test/cover.jpeg
---

⌨️ **Typing Speed Test** measures how fast and accurately you type. Choose a 15, 30, or 60-second round, type the words as they stream by, and see your WPM, accuracy, and personal best.

<iframe src="https://remarkablegames.org/typing-speed-test/" title="Typing Speed Test" frameBorder="0" width="100%" height="720" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/typing-speed-test)
- [itch.io](https://remarkablegames.itch.io/typing-speed-test)
- [remarkablegames](https://remarkablegames.org/typing-speed-test/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/typing-speed-test/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/typing-speed-test/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/typing-speed-test/releases/latest/download/linux.zip)

## How to Play

1. Choose a 15, 30, or 60-second round.
2. Start typing the words shown. The timer begins with your first letter.
3. Press `Space` to commit the current word and move to the next one.
4. Press `Backspace` to fix a mistake, or to reopen the previous word when the current word is empty.
5. Keep typing until time runs out, then review your WPM, accuracy, and personal best.

Your best score for each round length is saved in your browser.

## Features

- **Timed rounds:** choose 15, 30, or 60 seconds.
- **Live stats:** see your WPM, accuracy, and countdown update as you type.
- **Word stream:** a 3-line, auto-scrolling word display keeps the next words in view.
- **Personal bests:** your best WPM for each round length is saved locally.
- **Wavedash:** achievements and leaderboard submissions for your best scores.
- **Sound effects:** audio feedback for controls, duration selection, and the end of a round.
- **Light/dark mode:** adapts to your system color scheme.
- **Responsive:** plays on desktop and mobile.

## Scoring

- **WPM:** counted from correct characters, including the implied space between committed words.
- **Accuracy:** measured from your letter keystrokes, so mistakes lower your accuracy as well as your speed.

## Credits

Sound effects from [websfx]({% post_url 2026/2026-10-04-websfx %}).

## Background

Built with [vite-react-tailwind-template](https://github.com/remarkablegames/vite-react-tailwind-template), using [React](https://react.dev/) and [Tailwind CSS](https://tailwindcss.com/).

I wanted to create a ranked typing game with a leaderboard that measures WPM. I chose a timed stream of words instead of fixed passages, since generated words—similar to [Monkeytype](https://monkeytype.com/)—make it harder to cheat and easier to build typing proficiency.

The game is designed primarily for desktop, but it's responsive and works on mobile. It also supports light and dark modes.

Check out the source code on [GitHub](https://github.com/remarkablegames/typing-speed-test) and give the game a play!
