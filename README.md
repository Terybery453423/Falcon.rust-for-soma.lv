# Soma Quiz Info Panel

**Install:** [soma-quiz-info.user.js](https://github.com/Terybery453423/soma.lv-autofiller/raw/main/soma-quiz-info.user.js)
(Tampermonkey will prompt you — just click *Install*.)

**Discord:** [discord.gg/AZswN4abXT](https://discord.gg/AZswN4abXT) — support, bug reports, and questions
**Issues:** [GitHub Issues](https://github.com/Terybery453423/soma.lv-autofiller/issues)

> **Use responsibly.** Auto-answering graded or homework quizzes may break
> your school's or teacher's rules. Use this to check your understanding, to
> study, or on practice quizzes where it's allowed. You are responsible for
> how you use it. See the full [Disclaimer](#disclaimer).

A Tampermonkey userscript for [app.soma.lv](https://app.soma.lv) that shows
the correct answers for the quiz question on screen in a small draggable
panel, and can optionally fill in and submit answers automatically.

<!-- TODO: add a screenshot or short GIF here -->

## Features

- **Answer panel** showing the correct answers for the current question, with
  the explanation when the site provides one.
- **Draggable and minimizable** window; step through captured questions with
  ◀ and ▶.
- **Supported question types:**
  - Multiple choice and multiple response
  - Free-text and fill-in-the-blank
  - Ordering (drag rows into the correct order)
  - Word bank (click a blank, then the word)
  - Connecting rows (click a left item, then its right partner)
- **Optional automation**, all **off by default** and reset on every page load:
  - **Auto-fill** — fills in the correct answers.
  - **Auto-submit** — submits once answers are filled (requires Auto-fill).
  - **Auto-next** — moves on to the next question after feedback (requires Auto-fill).
  - **Turbo** — shortens the waits between clicks. Drag gestures and the wait
    before submitting an ordering question are not shortened.
- **🐞 Log** — a live log of what the script is doing, with a **Copy log**
  button for bug reports.

## Requirements

- [Tampermonkey](https://www.tampermonkey.net/) (latest version recommended)
- A browser that supports userscripts: Chrome, Edge, Firefox, Safari, or an
  Android browser with extension support.

## Installation

### One-click (recommended)

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser.
2. Open the raw script URL:
   <https://github.com/Terybery453423/soma.lv-autofiller/raw/main/soma-quiz-info.user.js>
3. In Tampermonkey (if ur on pc) tap "file" and upload file or something similar.
4. Open or reload <https://app.soma.lv>. The panel appears in the
   bottom-right corner.

### Manual

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Open the Tampermonkey dashboard → **Create a new script**.
3. Tap edit then select all then edit again and paste, copy the script here:
   [`soma-quiz-info.user.js`](https://github.com/Terybery453423/soma.lv-autofiller/blob/main/soma-quiz-info.user.js).
4. Open or reload <https://app.soma.lv>.

The script runs at `document-start` so it can capture the quiz data the site
loads. **Reload the page after installing or updating the script**, then
start the quiz again.

## Usage

- **Read answers** — start a quiz. The panel fills in with the correct
  answers for the current question.
- **Drag the panel** — grab the title bar.
- **Minimize** — the **–** button. Click **+** to restore.
- **Step through questions** — ◀ and ▶ in the header.
- **Automation toggles** — in the row under the header:
  - **Auto-fill** fills in each question. Watch the first few to confirm it works.
  - **Auto-submit** and **Auto-next** only act while Auto-fill is on.
  - **Turbo** speeds up the clicks. Turn it off if clicks land before the page reacts.

## How it works

The script runs in the page context and hooks the page's `fetch`,
`XMLHttpRequest`, and `WebSocket` calls. It captures question data as it
loads, matches it to what's on screen, then either displays it or
clicks/types the answers. It does not contact any server of its own.

## Troubleshooting

- **"Waiting for quiz data…"** — reload the page, then start the quiz again.
- **"Question N is open, but its data was not captured"** — same fix. If it
  persists, open the 🐞 log and copy it into a bug report.
- **Auto-fill does nothing** — check the log. Messages like
  `could not match options` or `item not found` tell you what didn't match.
- **Clicks land too fast / options get unticked** — turn **Turbo** off.
- **Ordering question not solved** — the log shows which drag method was
  tried. Send the log in an issue.

## Known issues

- Not every question type on soma.lv is covered. Unsupported types show only
  the panel and must be answered manually. Please report unsupported types on
  the [Discord](https://discord.gg/AZswN4abXT) or in an
  [issue](https://github.com/Terybery453423/soma.lv-autofiller/issues).
- Matching depends on the page's exact text. Small formatting differences can
  cause "item not found."
- Site changes can break the script without warning.

## Reporting bugs

Open an [issue](https://github.com/Terybery453423/soma.lv-autofiller/issues)
or post in the [Discord](https://discord.gg/AZswN4abXT). Include:

- The question type (shown in the panel's grey line, e.g. `multi_choice`)
- What the panel showed and what the page did
- The log from the 🐞 button (**Copy log**)


## Contributing

Pull requests and issue reports are welcome. For larger changes, please open
an issue first to discuss the approach.

## License

<!-- TODO: add a license, e.g. MIT -->
Released under the [MIT License](LICENSE).

## Disclaimer

This project is not affiliated with Soma or its owners. It's provided as-is,
with no warranty. You are responsible for complying with your school's rules
and Soma's terms of service. Auto-answering graded or homework quizzes may
break your school's or teacher's rules — use this to check your understanding,
to study, or on practice quizzes where it's allowed.