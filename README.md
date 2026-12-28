# FROSTBURST 🥌❄️

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/kywi95/makefun-curling-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/kywi95/makefun-curling-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

Entry for the make.fun bounty [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125).

**8 ends, 4 stones a side, 3 rotating ice sheets — and one rule no
real rink allows: sweeping charges FROST, and 35 frost buys a FROST
BURST that bends your stone mid-slide.** Curl around the guard,
swing behind cover, or bend into the takeout nobody saw coming.

## How to play

- **Mouse** — aim the dotted curl line; **hold** to charge power,
  **release** to throw (the red ring shows where it stops)
- **A / D** — set the curl (left / none / right, in half steps);
  **W / S** fine-tune power; **Space** hold-and-release also throws
- While your stone slides, **hold mouse or Shift to SWEEP** — swept
  ice runs faster, the brush trail streaks the sheet, and every
  stroke charges your frost meter
- **Space** mid-slide — **FROST BURST**: spend 35 frost to bend the
  stone hard in its curl direction, right now
- **M** mute · **R** restart · click or Enter to start

Real curling underneath the frost: curl that grows as the stone
slows, elastic stone-on-stone takeouts, guards, draws, hog-line and
back-line removals, closest-to-the-button scoring, and the hammer
passing to the team that did not score (blank ends keep it). The AI
skip reads the house — it draws, guards its shot stone, and calls
takeouts on yours. Ice rotates every end: **Fast**, **Swingy**
(extra bend), **Heavy** (extra friction). Tied after 8 ends? An
extra end decides the cup.

## Run it

Serve the `game/` folder with any static server and open it in a
desktop browser — fully offline, no build step, no libraries, all
art is canvas paths and all sound is WebAudio synth.

Screenshot scenes (real game state, deterministic): `?shot=cover`,
`?shot=sweep`, `?shot=house`, `?shot=win`.

## Layout

- `game/index.html` — the whole game: sheet, physics, curl,
  sweeping and frost-burst mechanic, AI skip, 8-end match, HUD,
  title / end / cup screens
- `main.ts` — hand-in: copies `game/` + `screenshots/`, writes
  `dossier.json` via the vendored kit helper
- `screenshots/` — cover, sweep, house and cup renders
