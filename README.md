# Rubik's Clock · 7-Simul Trainer

A single-file, zero-dependency web trainer for the **Rubik's Clock**, focused on the **7-simul** solving method. Open `index.html` in any modern browser — no build step, no install, no server.

> scramble · visualize · step-solve · time

## Features

- **Random scramble generator** with a clean, readable notation (front pins + `y2` flip + back pins).
- **Dual-face visualization** — front and back dials rendered as interactive clock faces with raised/recessed corner pins, matching a real puzzle.
- **Three solving methods** to switch between:
  - **7-Simul · no-flip** *(7 moves)* — the simultaneous-turn method.
  - **Optimal · least-turning** *(analysis)* — fewest-turn solution.
  - **Beginner · one-wheel** *(front → y2 → back)* — the classic step-by-step approach.
- **Built-in timer** with inspection / pending / running / solved states for practice sessions.
- **Reveal cover** so you can attempt the solve before checking the answer.
- **Day / night dial themes** for comfortable practice.
- Fully **offline** and **self-contained** in one HTML file.

## Usage

1. Download [`index.html`](./index.html) (or `clock_7simul_trainer_v1.0.html`).
2. Open it in your browser.
3. Hit **Scramble**, set the two dials on your physical clock, then practice solving with your chosen method.

You can also run it from the web via GitHub Pages once enabled in the repo settings (Settings → Pages → deploy from `main`).

## Tech

Plain HTML + CSS + vanilla JavaScript. No frameworks, no dependencies, no tracking. The only external requests are to Google Fonts for typography.

## License

[MIT](./LICENSE) © 2026 shouxi-guo
