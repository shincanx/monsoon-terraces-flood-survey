# monsoon-terraces-flood-survey

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/shincanx/monsoon-terraces-flood-survey/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/shincanx/monsoon-terraces-flood-survey/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Monsoon Terraces — Flood Survey Flight.** A complete original flight game
built for make.fun's “Make the best flight game” bounty. You fly a
bright-yellow survey plane through warm rain over flooded rice terraces, a
winding river, a harbour town, a lighthouse headland and a misty turbine
ridge. Thread the eight flood-gauge rings in order, watch your fuel, then
land on the wet runway to finish the survey.

![Chase view over the terraces](screenshots/1-terrace-chase.jpg)
![Cockpit with lit instruments](screenshots/2-cockpit-town.jpg)
![Wet runway approach](screenshots/3-runway-approach.jpg)
![Turbine ridge](screenshots/4-turbine-ridge.jpg)

## Run it

```sh
node serve.ts
# then open http://localhost:8080 in desktop Chrome
```

Or serve `game/` with any static file server. The game is one static page —
no build step, no network requests, no external assets. Everything is
procedural: the terrain, town, trees, weather, aircraft and sound are all
generated in code (WebGL + WebAudio, no libraries).

## How to fly

- **Mouse** steers, **wheel** is throttle
- **W/S** throttle, **A/D** or **←/→** bank, **↑/↓** pitch, **Q/E** rudder
- **Shift** boost, **Space** air-brake, **F** flaps, **C** chase/cockpit camera
- **P** pause, **R** restart, **Enter**/click to start

The HUD shows altitude, speed and heading big and lit, plus a compass strip,
artificial horizon, survey minimap, fuel gauge and the next flood gauge's
name and distance. The flight model has throttle, bank-to-turn, stall with
buffet shake, wind gusts in the rain, flaps, fuel burn, refuelling landings
and a scored touchdown. Fly too slowly and you stall; touch down gently on
the strip (PAPI lights and edge lights mark it) to refuel or, with all eight
gauges read, to win.

## Layout

- `game/index.html` — the whole game (static, offline)
- `main.ts` — Node 22 entry that copies `game/` + `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — real renders of the game running
- `serve.ts` — tiny local static server

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
