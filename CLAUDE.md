# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids on a plain HTML5 canvas. No dependencies, package.json, bundler, linter or test suite.

## Commands

```bash
npx serve .             # serve at http://localhost:3000 (opening index.html directly also works)
node --check game.js    # syntax check; behavior has to be verified by playing in a browser
```

## Conventions

- All game logic lives in `game.js`, loaded by `index.html` as a classic script (no ES modules, so `file://` keeps working).
- Code comments, on-screen text and the README are in Spanish. Keep new ones in Spanish.

## Architecture

- **Loop:** `loop()` calls `update(dt)` then `draw()`. `dt` is in seconds and capped at 0.05. Speeds and timers are per second, except ship `DRAG`, which is applied once per frame and so depends on frame rate.
- **State:** module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`), reset by `initGame()`.
- **State machine:** `state` is `'playing'`, `'dead'` (2 s respawn delay, asteroids keep moving) or `'gameover'` (only particles move, Space restarts). `update()` returns early for the last two, so anything that animates must be updated in each branch where it should move.
- **Entities:** `Bullet`, `Asteroid`, `Ship` and `Particle` each have `update(dt)` and `draw()`. Removal is by setting `dead` and filtering the array afterwards. `Ship` is the exception: it is reused through `reset()`.
- **Asteroid sizes:** size 1–3 indexes `RADII`, `SPEEDS` and `POINTS` (index 0 is unused). `split()` returns two asteroids one size smaller.
- **Collisions:** circle distance checks inside `update()`. Bullets and asteroids wrap around the edges (particles do not), but collision distance does not account for wrapping.
- **Input:** `keys` holds held keys; `pressed(code)` consumes a one-shot press. A press that nothing consumes stays latched until that key's next keydown event.
- **Canvas size:** 800×600 is set both in `index.html` and as `W`/`H` in `game.js`.

## README

`README.md` holds the controls and scoring table; update it when either changes. Its game description still mentions power-ups and a shooting star, which were removed from the code.
