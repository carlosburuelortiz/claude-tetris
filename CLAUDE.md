# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Vanilla JS Tetris (HTML5 Canvas + CSS). No dependencies, no `package.json`, no build, no lint, no tests. README is in Spanish.

## Running

Open `index.html` directly, or serve statically: `python3 -m http.server 8000` then visit `http://localhost:8000`.

## Architecture

Three files, all logic in `game.js` (~300 lines, `'use strict'`, global script, no modules):

- `index.html`: `<canvas id="board">` (300×600), `<canvas id="next-canvas">` preview, HUD elements (`score`, `lines`, `level`), overlay (`overlay`, `overlay-title`, `overlay-score`, `restart-btn`) for pause/game over. `game.js` grabs these by ID at load; renaming an ID breaks it.
- `style.css`: dark/retro theme.
- `game.js`:
  - Board = `ROWS × COLS` matrix; `0` empty, `1–9` = index into `COLORS`/`PIECES` (index 0 is `null` in both).
  - State is module-level `let` vars (`board, current, next, score, lines, level, paused, gameOver, ...`), reset by `init()`.
  - Loop: `requestAnimationFrame` `loop(ts)` accumulates `dropAccum`; drops one row when `>= dropInterval`, else `lockPiece()` → `merge` / `clearLines` / `spawn`. `spawn()` collision triggers `endGame()`.
  - Rotation: `rotateCW` (transpose + reverse), `tryRotate` wall-kick tries ±1, ±2 columns.
  - Scoring: `LINE_SCORES` × level; hard drop +2/cell, soft drop +1/row. Level = `startLevel` (1–10, localStorage `tetris-start-level`, pause menu) + lines/10; `dropIntervalFor(level) = max(100, 1000 − (level−1)×90)`.
  - Ghost piece via `ghostY()`, drawn with alpha 0.2.

## Gotchas

- Changing `COLS`, `ROWS`, or `BLOCK` requires updating the `width`/`height` attributes of `<canvas id="board">` in `index.html` (`COLS×BLOCK` by `ROWS×BLOCK`).
- Controls: ←/→ move, ↑/X rotate, ↓ soft drop, Space hard drop, P/Esc pause (menu IDs `resume-btn`, `controls-btn`, `controls-list`, `start-level`; inputs blocked while open).
