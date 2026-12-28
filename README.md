# Spirit Catcher

A small browser game. Ghosts drift up from a graveyard, and you have one minute until sunrise to catch as many as you can.

## Play

**[Play it in your browser](https://williamluisayuso.github.io/spirit-catcher/)**

To play offline, download `index.html` and open it in any modern browser. There is nothing to install or build.

Click or tap the ghosts before they fade:

| Ghost | Effect |
| --- | --- |
| Wandering spirit | +1 |
| Wisp (small and fast) | +3 |
| Golden phantom | +5, and adds 3 seconds |
| Red-eyed wraith | −3, leave it alone |
| Angel (Hard level only) | Ends the hunt |

Quick catches in a row build a combo: 4 or more doubles your points, and 8 or more triples them.

Press `Esc` to pause.

## Features

- Easy and Hard levels
- Music and sound effects generated live with Web Audio, plus recorded voice clips
- Seven languages: English, Spanish, Catalan, French, German, Italian and Portuguese
- Personal best scores, saved in your browser

## How it's built

Everything is in `index.html`: plain HTML, CSS and JavaScript drawn on a canvas, with no dependencies. The fonts load from Google Fonts, and the game falls back to system fonts when offline.

## License

[MIT](LICENSE)
