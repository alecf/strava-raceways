# AGENTS.md

Rules for AI agents working in this repository. `CLAUDE.md` only imports this file.

## Project

Strava Raceways builds a 3D model of runs and rides. Python (Google App Engine) backend in `main.py` and `raceways/`; Polymer/Grunt front end in `app/`.

## Commands

- Package manager: Bun only (`packageManager` in `package.json`). Never use npm, pnpm or yarn, and commit `bun.lock`.
- Install: `bun install --ignore-scripts` (old `jpegtran-bin` postinstall fails on current Node).
- Lint: `bun run lint` (Biome is the only linter; do not add ESLint or JSHint).
- Test: `bun run test` (Mocha in Node). Build: `bun run build` (runs `bower install`, then Grunt; Bower needs the `webcomponentsjs` resolution in `bower.json`).
- Known failure that predates this file: `python3 -m unittest discover tests` (needs Python 2-era deps), so CI does not run it. There is no type check (no TypeScript).

## Pull requests

- Before opening every pull request, run `/code-review` in a fresh subagent (not the session that wrote the change) and fix or answer what it finds.
- Keep one commit per concern, and run lint before the last commit.
- Pin GitHub Actions to a full commit SHA.
