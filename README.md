# Puddle Kart GP

![Competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![Rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/lin211123/kart-racer-game/rank.svg)
![Reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/lin211123/kart-racer-game/reward.svg)

An entry for the make.fun bounty [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

## What it does

Puddle Kart GP is a complete, original top-down kart racer in a single
self-contained `game/index.html` — no network, no libraries, just canvas 2D.
You start on pole against seven AI rivals (Miso, Pico, Bram, Suki, Otto,
Fern and Noodle) and race three laps around Puddle Park: a spline track
with kerbs, ponds, trees, a checkerboard start line and a starting grid.

- **Driving:** WASD / arrow keys, Shift to drift (release a long drift for
  a boost), Space to use your item, P pause, M mute, R restart. Hold the
  mouse to steer toward the pointer; click the title/results buttons.
- **Items:** drive through `?` boxes for a Turbo Pudding boost, a Bubble
  Shield, a Jam Slick to drop behind you, or — when you're trailing — a
  Comet Star. Orange chevron pads give a free boost; grass slows you down.
- **Race structure:** traffic-light countdown, lap counter with lap/best
  times, live position and standings, minimap, speedometer, item slot,
  spin-outs, kart-to-kart bumps, confetti and a full results table.
- **Screenshot staging:** `game/index.html?shot=title|grid|race|finish`
  renders those real game states immediately.

Run the hand-in locally with `MAKEFUN_OUTPUT_DIR=out node main.ts`, which
copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.
