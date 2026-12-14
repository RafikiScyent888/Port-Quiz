# Port & Protocol Game Hub (Port Quiz) — project context

Read with `/root/.claude/CLAUDE.md`, which sets the rules and wins over this file: push to GitHub after each verified change,
AAA contrast on painted pixels, the royal palette, the program footer, Easier reading everywhere.

## What this is

Five games for drilling ports and protocols (`quiz.html`, `match.html`, `memory.html`, `blitz.html`, `secure.html`) and the hub
(`index.html`) with the exam picker that narrows every game to one exam's ports. The port lists are in `data.js`. Static, no build
step; GitHub Pages serves `main`. Easier reading is the program's `cwp-easier-reading.js`.

## The accreditation pass (14 December 2026)

The owner, 14 December 2026: "Yes, start on the quick wins" (the tiles, the Face-off games, Port Quiz, the Retake Planner).
- **The program footer** on all six pages: each game's one-line disclaimer became it; the hub's own note stays above it, now naming
  every exam it covers (it said A+ Core 1 only).
- **The hub's softer text** (`--muted`) lighter: it was 5.4-6.9:1 on the glow behind the header and on the source card. **The exam
  banner's link** in each game lighter (#8fd0ff was 6.8-6.9:1 on the banner).
- **CySA+ is CS0-004** in the picker's label, `data.js` and the README (the owner, 13 December 2026: "change CySA to CS0-004").

Before: 14 of 545 runs under the floor as the pages opened, 4 kinds after presses, 12 footer failures. Now none.

## Checks: `verify/` (need Playwright and Chromium; not needed to run the site)

`bash verify/all.sh` runs the program's tools (see CySA-Sims' and Network-Sims' CLAUDE.md for how each works and was
calibrated), with `aaa-focus.mjs`: every link and button reached by Tab and then hovered, each state measured.
