# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Asteroids arcade clone in plain HTML5 Canvas and ES6+ JavaScript. No dependencies, bundler or package manifest; keep it that way unless asked otherwise. `index.html` loads `game.js` as a classic script (not a module), and all game logic lives in that file.

## Running

Open `index.html` directly in a browser, or serve it and visit `http://localhost:3000`:

```bash
npx serve .
```

There is no build, lint or test setup. Verify changes by playing the game in a browser. `node --check game.js` catches syntax errors only.

## Architecture (`game.js`)

- **Loop:** `loop()` runs on `requestAnimationFrame` and calls `update(dt)`, then `draw()`. `dt` is in seconds, capped at 0.05. Speeds and timers are per second, except ship `DRAG`, which is applied once per frame and so depends on frame rate.
- **State:** the game is held in module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`, `deadTimer`), reset by `initGame()`. `state` is `'playing'`, `'dead'` (respawn delay) or `'gameover'`. `update()` returns early for the last two, and each branch picks what keeps animating, so a new entity type must be added to each relevant branch and to `draw()`.
- **Entities:** `Ship`, `Bullet`, `Asteroid` and `Particle` each have `update(dt)` and `draw()`. They are removed by setting `dead = true` and filtering their arrays. During collision checks, asteroid fragments are collected in a separate array and appended after the loop.
- **Asteroid tuning:** `RADII`, `SPEEDS` and `POINTS` are indexed by size 1 (small) to 3 (large); index 0 is unused.
- **Space and collisions:** the playfield is toroidal through `wrap()`, though particles don't wrap. Collisions are circle checks using `dist()`, which ignores wrapping across edges. The canvas is 800×600, set both in `index.html` and as `W`/`H` in `game.js`.
- **Input:** `keys` holds held keys (rotation, thrust). `pressed(code)` consumes a single key press (shooting, restart).
- **Levels:** clearing all asteroids calls `nextLevel()`, which spawns `3 + level` large asteroids (the first level has 4).

## Conventions

Code comments, in-game text and `README.md` are in Spanish. Write new ones in Spanish too.

## README caveat

`README.md` still mentions power-ups and a shooting-star asteroid. Both were removed from the game, so treat `game.js` as the source of truth.
