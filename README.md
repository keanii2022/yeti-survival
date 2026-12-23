# Yeti Survival

[![tests and deploy](https://github.com/keanii2022/yeti-survival/actions/workflows/deploy.yml/badge.svg)](https://github.com/keanii2022/yeti-survival/actions/workflows/deploy.yml)

A 3D browser game I'm building with my son. Collect embers to stay warm while a yeti hunts you. Break its line of sight and hide.

**[Play it](https://keanii2022.github.io/yeti-survival/)**

## In the game

- The yeti searches where it last saw you and checks the sheds.
- Warmth, stamina, items, levels, and Easy, Medium and Hard modes.
- Works on phones with touch controls.

## Controls

**WASD** move, **Shift** sprint, **Space** jump, **1–4** use an item, **R** drop, **left-click** look behind, **V** switch camera, **Esc** pause.

## Run it

```bash
npm install
npm test
npm run dev
```

Tests run on every push. A failing test stops the deploy.

## Built with

React, React Three Fiber, Rapier, zustand, howler.js, and Claude Code. Build log: [NOTES.md](NOTES.md)
