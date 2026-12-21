# Aurora Ring Run — Penguin Airways

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/rayhelsabo954-glitch/aurora-ring-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/rayhelsabo954-glitch/aurora-ring-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-flight-game-20261220-1200)'s "Make the best flight game" bounty.

A complete, original flight game that plays offline in a desktop browser
from its own static files. No libraries, no network requests, no build step:
open `game/index.html` (or run `node serve.ts` and visit the printed URL).

Captain Pip the penguin needs a pilot. Thread **12 glowing rings** over
Aurora Bay — pine valleys, a harbour village, wind turbines and a striped
lighthouse on the coast — then put the gear down and grease the landing on
**runway 09** before the aurora fades.

## How to play

- **WASD / arrow keys** — pitch and roll (pull back to climb)
- **Hold the mouse** — steer toward the pointer; **touch buttons** on mobile
- **R / F** — throttle up/down · **Shift** — boost · **B** — brake
- **G** — landing gear · **C** — chase / cockpit / wide camera
- **P** — pause · **M** — mute · **Enter** — start / restart

Chain rings quickly for combo bonuses, watch the stall and terrain
warnings, follow the gold beacon to the next ring, and use the green
glideslope diamonds on final approach. Your touchdown, centreline accuracy
and time decide the **S / A / B / C** grade; the best score is kept locally.

## What's inside

- A hand-written software 3D engine (projection, painter-sorted terrain
  mesh, fog, billboards) in a single `game/index.html`
- Recognisable terrain: bay, beaches, pasture, pine forest, snowcaps,
  village, lighthouse, turbines, runway with markings, edge lights,
  windsock, hangars and tower
- Full flight HUD: compass tape with heading, airspeed and altitude tapes,
  throttle, vertical speed, gear state, mission card, minimap, target
  marker and off-screen direction arrow
- Synthesized engine, wind, chime and fanfare audio (WebAudio, no assets)
- Deterministic screenshot poses via `?shot=cover|rings|coast|landing`

`main.ts` (Node 22) hands the game in: it copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored
make.fun library in `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`. All code, art, names and sounds are original.
