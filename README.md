# typetest

A minimal, dark-themed typing speed test. Zero dependencies, zero build step — one HTML file.

![preview](preview.png)

## Features

- Live **WPM**, **accuracy**, and **time** stats as you type
- Per-character feedback (correct / wrong with underline)
- Blinking caret, current-word highlight, smooth restarts
- Graded results screen with a verdict on your speed
- `ESC` or the restart button for a new round — random text each time

## Run it

Open `index.html` in any browser. That's it.

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## GitHub Pages

This repo is ready to publish via **Settings → Pages → Deploy from branch → main / root**.
