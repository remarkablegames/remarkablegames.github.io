---
layout: post
title: Word Weaver
date: 2026-12-20 19:11:46
excerpt: 🧵 [Word Weaver](/posts/word-weaver) is a timed puzzle where you find as many words as you can from a set of letters.
categories: word weaver game word puzzle web react typescript
image: https://remarkablegames.org/word-weaver/cover.jpeg
---

🧵 **Word Weaver** is a timed puzzle where you find as many words as you can from a set of letters.

<iframe src="https://remarkablegames.org/word-weaver/" title="Word Weaver" frameBorder="0" width="100%" height="900" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/word-weaver)
- [itch.io](https://remarkablegames.itch.io/word-weaver)
- [remarkablegames](https://remarkablegames.org/word-weaver/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/word-weaver/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/word-weaver/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/word-weaver/releases/latest/download/linux.zip)

<iframe width="560" height="315" src="https://www.youtube.com/embed/2cPfHL5wHis" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## How to Play

- **Start:** Each round begins with 30 seconds and an easy set of seven letters. Difficulty rises as you play: easy for the first 30 seconds, normal for the next 30, then hard.
- **Time-bank loop:** Each valid word adds 3 seconds, plus a 1-second bonus for a word of three or more letters. A seven-letter pangram adds another 2 seconds. The round ends when the clock reaches zero.
- **Scoring:** Three-letter words are worth 1 point, with 1 additional point for each extra letter. A seven-letter word is worth 5 points; a seven-letter pangram earns a +3 bonus, for 8 points total.
- **Momentum:** Consecutive valid words build a bonus: +1 for the second word in a row, up to +5. A wrong guess, duplicate, or word shorter than three letters resets the chain.
- **New letters:** Click `New letters` or press <kbd>Space</kbd> while the page is focused to swap all seven letters for a random puzzle from the current difficulty tier. This costs 3 seconds; your score, chain, and word count carry over.
- **Build words:** Type letters or tap the tiles. Each tile can be used once per word, and words must be at least three letters long.
- **Controls:** Press <kbd>Enter</kbd> to submit a word, <kbd>Backspace</kbd> to remove the last letter, <kbd>Escape</kbd> to clear your input, and <kbd>Shift</kbd> to shuffle the tiles. On the start or results screen, press <kbd>Space</kbd> or <kbd>Enter</kbd> to start or try again.
- **High score:** Your highest score is saved locally.
- **Compatibility:** The game works on mobile and desktop and supports dark mode.

## Credits

### Words

The 60 precomputed letter sets are generated using the [ENABLE1](https://github.com/dolph/dictionary/blob/master/enable1.txt) word list. They include only isograms of 3–7 letters; blocked words (slurs, profanity, and explicit terms) are excluded, and `S` is omitted to keep the sets from becoming too easy. The 20 sets in each difficulty tier are ranked by how approachable their words are, with familiar, shorter words preferred for the easy tier.

### Sounds

Sound effects from [websfx]({% post_url 2026/2026-10-04-websfx %}).

## Background

Built with [vite-react-tailwind-template](https://github.com/remarkablegames/vite-react-tailwind-template), using [React](https://react.dev/) and [Tailwind CSS](https://tailwindcss.com/).

I wanted to create a fast-paced word puzzle where every correct word earns you more time. The difficulty ramps up from easy to hard, while consecutive valid words build a streak and reward your momentum. If the player gets stuck, you can get a new set of letters for a small time penalty. I find this game to be good training for Scrabble players.

Check out the source code on [GitHub](https://github.com/remarkablegames/word-weaver) and give the game a play!
