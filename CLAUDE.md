# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas + vanilla JS. No bundler, no dependencies, no package.json, no tests, no linter. Code comments and UI strings are in Spanish; keep that convention.

## Running

Open `index.html` directly in a browser, or serve locally with `npx serve .` (http://localhost:3000). Reload the page to see changes.

## Architecture

All logic lives in `game.js` (loaded as a classic script by `index.html`, strict mode, all top-level globals). The canvas is a fixed 800x600 (`W`/`H` constants must match the `<canvas>` attributes in `index.html`).

- **Entities** (`Ship`, `Asteroid`, `Bullet`, `Particle`): classes with `update(dt)` / `draw()` that draw directly to the global `ctx`. Removal is by setting `dead = true`; arrays are filtered each frame in `update()` rather than spliced.
- **World is toroidal**: positions wrap with `wrap(v, max)`. Particles are the exception and do not wrap.
- **Game state**: module-level `let` variables (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`) plus a `state` string: `'playing' | 'dead' | 'gameover'`. `update(dt)` branches on `state` first; `'dead'` is a 2s respawn timer during which asteroids keep moving.
- **Loop**: `requestAnimationFrame` → `update(dt)` then `draw()`. `dt` is in seconds and clamped to 0.05.
- **Input**: `keys` tracks held keys by `e.code`; `justPressed` + `pressed(code)` gives a one-shot edge-triggered read (consumed on read). Shooting and restart use `pressed('Space')`; movement uses `keys[...]`.
- **Asteroid tuning** is indexed by size via parallel arrays `RADII`, `SPEEDS`, `POINTS` (index 0 unused; sizes 1–3). Smaller asteroids are worth more points. `split()` yields two of `size - 1`.
- **Collisions** are circle-based using `dist()`; the ship-vs-asteroid test uses `a.radius * 0.82` to be forgiving. Ship is immune while `ship.invincible > 0` (also drives the respawn blink in `Ship.draw`).
- **Levels**: clearing all asteroids calls `nextLevel()`, which spawns `3 + level` asteroids outside a safe radius around the center and resets the ship.
