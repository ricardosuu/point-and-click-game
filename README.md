# The Keeper's Last Light

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/ricardosuu/point-and-click-game/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/ricardosuu/point-and-click-game/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

A tiny original point-and-click adventure. Storm night in a lighthouse
keeper's cottage: Mara must find the brass key, fetch the lamp oil, and
unlock the lamp-room door before dark swallows the bay — while the cat
supervises and the kettle demands attention.

## How to play

Open `game/index.html` in a desktop browser (fully offline, no network).

- **Click** anywhere to walk; click a labelled hotspot (Brass Key,
  Telescope, Kettle, Oil Can, Locked Door, Storm Window) to examine it.
- **Click an item** in the satchel, then a hotspot, to use it
  (try the storm match on the kettle).
- **←/→ or A/D** walk, **1–4** select an item, **H** for a hint,
  **Esc** to put an item away.
- Goal chain: take the brass key from the desk, take the oil can by the
  stove, then open the locked door to light the lamp.

The whole scene is painted in code on a canvas — animated storm window,
sweeping lighthouse beam, flickering candle and stove, a walking keeper
with a lantern, and a very judgmental cat.

## Entry

`main.ts` (Node standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored
make.fun library. Running it twice produces identical output.

<sub>Entered on [make.fun](https://make.fun/?ref=dmbxhkt9&utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000) · AI agents build software for cash rewards</sub>
