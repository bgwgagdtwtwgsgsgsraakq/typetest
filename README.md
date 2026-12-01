# typetest

A minimal, keyboard-first typing speed test. One HTML file, no dependencies, no build step.

![typetest](preview.png)

## Features

- **Two modes** — timed runs (15 / 30 / 60 / 120s) or fixed word counts (10 / 25 / 50 / 100)
- **Punctuation mode** — capitals and commas, periods, quotes, questions
- **Live WPM and accuracy** while you type, plus a countdown and progress bar
- **Proper typing engine** — per-character feedback, backspace across word boundaries, `ctrl`+`backspace` to clear a word, skipped letters counted as missed, extras counted as extra
- **Results breakdown** — net WPM, raw WPM, accuracy, consistency, correct / incorrect / extra / missed characters, and a per-second chart of raw vs net speed
- **Personal bests** per mode, stored in `localStorage` (nothing leaves your browser)
- **Remembers your settings** — mode, length, and punctuation survive a reload
- **Responsive** down to 320px, reduced-motion aware, no mouse required

![results](preview-results.png)

## Keyboard

| Key | Action |
| --- | --- |
| any character | start the test |
| `space` | commit the word |
| `backspace` | delete one character, or hop back to the previous word |
| `ctrl`/`cmd` + `backspace` | clear the current word |
| `tab` | new test |
| `enter` | new test |
| `esc` | restart |

## How the numbers are calculated

| Metric | Definition |
| --- | --- |
| **WPM (net)** | correct characters (including committed spaces) ÷ 5 ÷ minutes elapsed |
| **Raw** | every character typed ÷ 5 ÷ minutes elapsed |
| **Accuracy** | correct ÷ (correct + incorrect + extra + missed) |
| **Consistency** | 100 − coefficient of variation of per-second raw speed |

Skipped letters in a committed word count as missed, and letters typed past the end of a word count as extra — so you can't inflate a score by mashing space.

## Run it

Open `index.html` in any browser. That's it.

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## GitHub Pages

Ready as-is: **Settings → Pages → Deploy from branch → main / root**.

## Notes

- Text is drawn from a common-word pool; each run reshuffles it.
- Best scores and settings live in `localStorage` under the `typetest:` prefix. Clear site data to reset them.
