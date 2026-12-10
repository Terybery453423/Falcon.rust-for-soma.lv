<p align="center">
  <img src="https://raw.githubusercontent.com/Terybery453423/Falcon.rust-for-soma.lv/main/github-header-banner.png" alt="Soma Quiz Info Panel banner" width="100%">
</p>

<h1 align="center">Soma Quiz Info Panel</h1>
<p align="center"><em>A Tampermonkey userscript that shows the correct answers for quizzes on <a href="https://app.soma.lv">app.soma.lv</a></em></p>

<p align="center">
  <a href="https://github.com/Terybery453423/soma.lv-autofiller/raw/main/soma-quiz-info.user.js">
    <img src="https://img.shields.io/badge/⬇%20Install%20Userscript-2ea44f?style=for-the-badge" alt="Install">
  </a>
  <a href="https://discord.gg/AZswN4abXT">
    <img src="https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
  </a>
  <a href="https://github.com/Terybery453423/soma.lv-autofiller/issues">
    <img src="https://img.shields.io/badge/Report%20a%20bug-d73a49?style=for-the-badge&logo=github&logoColor=white" alt="Issues">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/Platform-app.soma.lv-orange?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Runs%20in-Tampermonkey-blue?style=flat-square" alt="Tampermonkey">
</p>

---

> [!WARNING]
> **Use responsibly.** Auto-answering graded or homework quizzes may break
> your school's or teacher's rules. Use this to check your understanding, to
> study, or on practice quizzes where it's allowed. You are responsible for
> how you use it. See the [Disclaimer](#disclaimer) below.

A small draggable panel that reads the quiz data as it loads and shows you the
correct answers — with optional auto-fill, auto-submit, and auto-next.

<!-- TODO: add a screenshot or short GIF of the panel here -->
<!-- <p align="center"><img src="./images/screenshot.png" alt="Soma Quiz Info Panel" width="600"></p> -->

---

## ✨ Features

- **Answer panel** showing the correct answers for the current question, plus
  the explanation when the site provides one.
- **Draggable, minimizable** window — step through captured questions with ◀ and ▶.
- **Optional automation**, all **off by default** and reset on every page load.
- **🐞 Live log** with a **Copy log** button for bug reports.

### Supported question types

| Question type | Supported |
|---|:---:|
| Multiple choice / multiple response | ✅ |
| Free-text / fill-in-the-blank | ✅ |
| Ordering (drag rows) | ✅ |
| Word bank (click blank → word) | ✅ |
| Connecting rows (left → right) | ✅ |

### Automation toggles

| Toggle | What it does | Requires |
|---|---|---|
| **Auto-fill** | Fills in the correct answers | — |
| **Auto-submit** | Submits once answers are filled | Auto-fill |
| **Auto-next** | Moves on after feedback | Auto-fill |
| **Turbo** | Shortens the waits between clicks | — |

> [!TIP]
> Turn **Turbo** off if clicks start landing before the page reacts.

---

## 📦 Requirements

- [Tampermonkey](https://www.tampermonkey.net/) (latest version recommended)
- A browser that supports userscripts: Chrome, Edge, Firefox, Safari, or an
  Android browser with extension support.

## 🚀 Installation

### One-click (recommended)

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser.
2. Open the raw script URL:
   <https://github.com/Terybery453423/soma.lv-autofiller/raw/main/soma-quiz-info.user.js>
3. Tampermonkey intercepts the page and shows an **Install** screen — click **Install**.
4. Open or reload <https://app.soma.lv>. The panel appears in the bottom-right corner.

> [!NOTE]
> **If Tampermonkey doesn't prompt:** download the file and import it via
> Tampermonkey dashboard → **Utilities** → **Import from file**.

### Manual

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Open the Tampermonkey dashboard → **Create a new script**.
3. Select all (<kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>Cmd</kbd>+<kbd>A</kbd>) and delete the template.
4. Paste the contents of
   [`soma-quiz-info.user.js`](https://github.com/Terybery453423/soma.lv-autofiller/blob/main/soma-quiz-info.user.js).
5. Save with <kbd>Ctrl</kbd>+<kbd>S</kbd> (or <kbd>Cmd</kbd>+<kbd>S</kbd>).
6. Open or reload <https://app.soma.lv>.

> [!IMPORTANT]
> The script runs at `document-start` so it can capture the quiz data the site
> loads. **Reload the page after installing or updating**, then start the quiz
> again.

---

## 🎮 Usage

- **Read answers** — start a quiz. The panel fills in with the correct answers
  for the current question.
- **Drag the panel** — grab the title bar.
- **Minimize** — the **–** button; click **+** to restore.
- **Step through questions** — ◀ and ▶ in the header.
- **Automation toggles** — the row under the header. Watch the first few
  questions when you enable Auto-fill to confirm it's working.

<details>
<summary><strong>⚙️ How it works (click to expand)</strong></summary>

The script runs in the page context and hooks the page's `fetch`,
`XMLHttpRequest`, and `WebSocket` calls. It captures question data as it
loads, matches it to what's on screen, then either displays it or
clicks/types the answers.

**It does not contact any server of its own.**

</details>

---

## 🔧 Troubleshooting

- **"Waiting for quiz data…"** — reload the page, then start the quiz again.
- **"Question N is open, but its data was not captured"** — same fix. If it
  persists, open the 🐞 log and copy it into a bug report.
- **Auto-fill does nothing** — check the log. Messages like
  `could not match options` or `item not found` tell you what didn't match.
- **Clicks land too fast / options get unticked** — turn **Turbo** off.
- **Ordering question not solved** — the log shows which drag method was
  tried. Send the log in an issue.

## ⚠️ Known issues

- Not every question type on soma.lv is covered. Unsupported types show only
  the panel and must be answered manually. Please report them on
  [Discord](https://discord.gg/AZswN4abXT) or in an
  [issue](https://github.com/Terybery453423/soma.lv-autofiller/issues).
- Matching depends on the page's exact text. Small formatting differences can
  cause "item not found."
- Site changes can break the script without warning.

---

## 🐛 Reporting bugs

Open an [issue](https://github.com/Terybery453423/soma.lv-autofiller/issues)
or post in the [Discord](https://discord.gg/AZswN4abXT). Include:

- The question type (shown in the panel's grey line, e.g. `multi_choice`)
- What the panel showed and what the page did
- The log from the 🐞 button (**Copy log**)

> [!CAUTION]
> **Don't include personal account data or screenshots that show your name
> or student ID.**

## 🤝 Contributing

Pull requests and issue reports are welcome. For larger changes, please open
an issue first to discuss the approach.

## 📄 License

Released under the [MIT License](https://github.com/Terybery453423/Falcon.rust-for-soma.lv/blob/main/LICENSE).

## Disclaimer

This project is not affiliated with Soma or its owners. It's provided as-is,
with no warranty. You are responsible for complying with your school's rules
and Soma's terms of service. Auto-answering graded or homework quizzes may
break your school's or teacher's rules — use this to check your understanding,
to study, or on practice quizzes where it's allowed.

---

<p align="center">
  <sub>Made for <a href="https://app.soma.lv">app.soma.lv</a> · Not affiliated with Soma</sub>
</p>