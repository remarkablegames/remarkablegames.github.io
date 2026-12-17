---
layout: post
title: Solitaire
date: 2026-12-17 18:47:11
excerpt: ♠️ [Solitaire](/posts/solitaire) is a Klondike card game. Move cards in alternating colors, uncover hidden cards, and build each suit from Ace to King to clear the board.
categories: solitaire game klondike react typescript web
image: https://remarkablegames.org/solitaire/cover.jpeg
---

♠️ **Solitaire** is a Klondike card game. Move cards in alternating colors, uncover hidden cards, and build each suit from _Ace_ to _King_ to clear the board.

<iframe src="https://remarkablegames.org/solitaire/" title="Solitaire" frameBorder="0" width="100%" height="800" style="display: block; margin: 0 auto;"></iframe>

## Play

Play in your browser:

- [Wavedash](https://wavedash.com/games/klondike)
- [itch.io](https://remarkablegames.itch.io/solitaire)
- [remarkablegames](https://remarkablegames.org/solitaire/)

Or download for desktop:

- [Windows](https://github.com/remarkablegames/solitaire/releases/latest/download/windows.zip)
- [macOS](https://github.com/remarkablegames/solitaire/releases/latest/download/macos.zip)
- [Linux](https://github.com/remarkablegames/solitaire/releases/latest/download/linux.zip)

<iframe width="560" height="315" src="https://www.youtube.com/embed/9uI5fGe-4bg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## How to Play

- **Move cards**: click or tap a card to select it, then click or tap a destination pile. You can also drag and drop cards, or drag a face-up run from the tableau.
- **Auto-place**: double-click a card to auto-place it.
- **Cancel**: press `Escape` or click the selected card again to clear your selection.
- **Draw pile**: use the stock to draw cards; recycle the waste when the stock is empty. Choose draw 1 or draw 3 in the toolbar.

## Features

- **Card game**: classic 7-column Klondike deal with stock/waste, 4 foundations, and draw 1 or 3 cards.
- **Controls**: click/tap select-then-destination, double-click to foundation, `Escape` to cancel selection, and double-click to auto-place card.
- **Undo, score, and timer**: undo any move, track your score and moves, and start a new game at any time.
- **Auto finish**: when every remaining card can go to the foundations, this button appears in the toolbar and clicking it moves the cards home.
- **Saved progress**: your current game is saved in local storage, and lifetime statistics (wins, best time, fewest moves) are kept across games. Undoing a winning move also rolls back the win.
- **Responsive**: supports touch dragging via long-press, includes dark-mode styling, and scales the board to fit the cards on screen.
- **Accessibility**: accessible buttons, live announcements, focus styles, and an inert background while a dialog is open.

## Credits

### Music

- [Bossa Nova Jazz](https://pixabay.com/music/bossa-nova-bossa-nova-jazz-637865/)

### Sounds

- [Computer Mouse Click](https://pixabay.com/sound-effects/film-special-effects-computer-mouse-click-352734/)
- [Mouse click](https://pixabay.com/sound-effects/film-special-effects-mouse-click-290204/)
- [Placing playing card](https://pixabay.com/sound-effects/film-special-effects-placing-playing-card-522514/)
- [Taking playing card - 2](https://pixabay.com/sound-effects/film-special-effects-taking-playing-card-2-522516/)
- [Taking playing card 3](https://pixabay.com/sound-effects/film-special-effects-taking-playing-card-3-522513/)
- [Taking playing card](https://pixabay.com/sound-effects/film-special-effects-taking-playing-card-522520/)
- [success](https://pixabay.com/sound-effects/film-special-effects-success-340660/)

## Background

Built with [vite-react-tailwind-template](https://github.com/remarkablegames/vite-react-tailwind-template), I used [React](https://react.dev/), [Tailwind](https://tailwindcss.com/), [dnd-kit](https://dndkit.com/), and [Howler.js](https://howlerjs.com/).

I wanted to make a web version that's performant, accessible, mobile-friendly, and plays ambient jazz music in the background. The game also includes features like undo, score, timer, auto finish, saved progress in localStorage, and dark mode.

Check out the source code on [GitHub](https://github.com/remarkablegames/solitaire) and give the game a play!
