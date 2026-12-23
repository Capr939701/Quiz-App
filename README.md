# Quick Quiz App

An interactive browser-based multiple-choice quiz game built with vanilla HTML, CSS, and JavaScript.

## Features

- **Live Trivia Questions**: Fetches multiple-choice questions from the [Open Trivia Database API](https://opentdb.com/).
- **Progress & Scoring**: Displays question progress, a dynamic progress bar, immediate correct/incorrect visual feedback, and live score updates (`+10` points per correct answer).
- **High Scores Leaderboard**: Saves recent scores and high scores in browser `localStorage` (`end.html`, `highscores.html`).

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript (ES6+)
- Open Trivia DB API
- Browser `localStorage`

## Project Structure

```text
.
├── index.html          # Home screen (Play / High Scores)
├── game.html           # Quiz gameplay view
├── game.js             # Question loading, quiz loop, scoring
├── end.html / end.js   # Final score & save to leaderboard
├── highscores.html/.js # High scores leaderboard
├── questions.json      # Local sample questions dataset
└── style.css / game.css / highscores.css
```

## Running Locally

Because navigation uses root-relative links (`/game.html`, `/highscores.html`), serve the project root with a local static server rather than opening `index.html` directly via `file://`:

```bash
npx serve .
```

Or use the **Live Server** extension in VS Code.