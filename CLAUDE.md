# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file multiplication-times-table drill, shipped as one static HTML document (`index.html`). No build system, no package manager, no tests, no dependencies. Everything — markup, CSS, JS — lives in `index.html`. Deployed to GitHub Pages via `.github/workflows/deploy.yml` (pushes to `main` publish the site).

## Running / "developing"

- Open `index.html` directly in a browser (`open index.html` on macOS) or serve the directory with any static server (`python3 -m http.server`). There is no build, watch, lint, or test command.
- All persistence is `localStorage` under the key `drill_v1`. To reset state while debugging, clear that key in the browser's devtools (or `localStorage.removeItem('drill_v1')` in the console).

## Architecture

The whole app is one IIFE in the `<script>` block. Three logical layers:

1. **Persistent store** (`store`) — merged from `localStorage` on load; written back via `saveStore` after any user-visible state change (selected tables, duration, per-fact stats, session history). Shape:
   - `factStats[key]`: `{ seen, correct, totalMs, recentMs[] }` where `key = "${a}x${b}"`.
   - `sessions[]`: capped at 100; each entry records median time and accuracy.
   - `selectedTables[]`, `duration` (seconds).
2. **Ephemeral state** (`state`) — current screen, active question, session timing, pending results. Never persisted.
3. **Screens** — `setup` / `drill` / `results`, swapped by toggling `.hidden`. `showScreen(name)` is the single entry point for screen transitions.

### Fact-selection algorithm (the non-obvious part)

`pickNextFact` does weighted sampling over the pool `{selected tables} × {1..12}`, weighted by `weightFor(key)`:

```
weight = 0.5 + min(avgMs/2000, 3)  + (1 - accuracy) * 4
         ^base   ^speed penalty     ^error penalty
```

Unseen facts (`seen < 2`) get a flat weight of 3 to bootstrap. The last-asked fact is excluded from the pool unless it's the only option. If you change the weighting, keep the invariant that the weight is always positive and that newly-introduced facts surface promptly.

### Answer submission

Submission happens via **three** paths, all routed through `submitAnswer`:
- Enter keypress
- Input `blur` (with a non-empty value)
- 120 ms debounce after the typed length reaches the expected answer length (auto-submit)

Wrong answers flash red, show the correct answer for 900 ms, then advance. The debounce must be cleared on every submit path to avoid double-submits — preserve that if you touch input handling.

### Canvas chart

`drawChart` renders the last 20 session medians onto `#chart` with manual DPR scaling (`canvas.width = rect.width * dpr` + `ctx.scale(dpr, dpr)`). If you resize the canvas via CSS, the DPR handshake must stay or the line goes blurry.

## Conventions

- Vanilla JS, no frameworks, no transpilation. Keep it that way unless explicitly asked.
- CSS custom properties on `:root` drive the entire color palette (`--bg`, `--ink`, `--rule`, `--dim`, `--wrong`, `--paper`). Prefer editing those over hard-coding colors.
- The app is designed for mobile-first use (PWA-style meta tags, viewport locked, `-webkit-tap-highlight-color: transparent`). Preserve the no-zoom, no-callout touch behavior when editing interactive elements.
