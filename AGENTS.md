# AGENTS.md

Rules for AI agents working in this repository. `CLAUDE.md` only imports this file.

## Project

Strava Raceways builds a 3D model of runs and rides. Python (Google App Engine) backend in `main.py` and `raceways/`; Polymer/Grunt front end in `app/`.

## Commands

- Package manager: Bun only (`packageManager` in `package.json`). Never use npm, pnpm or yarn, and commit `bun.lock`.
- Install: `bun install --ignore-scripts` (old `jpegtran-bin` postinstall fails on current Node).
- Lint: `bun run lint` (Biome is the only linter; do not add ESLint or JSHint).
- Test: `bun run test`. Build: `bun run build`.
- Known failures that predate this file: `bun run test` (Grunt Mocha) and `bun run build` (needs `app/bower_components`; Bower dependencies conflict) fail, as does `python3 -m unittest discover tests`. The CI `test` and `build` jobs are non-blocking until fixed. There is no type check (no TypeScript).

## Pull requests

- Before opening every pull request, run `/code-review` in a fresh subagent (not the session that wrote the change) and fix or answer what it finds.
- Keep one commit per concern, and run lint before the last commit.
- Pin GitHub Actions to a full commit SHA.
