# WICK — a maze in the dark

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/Ohjangbum/wick-dark-maze-entry/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/Ohjangbum/wick-dark-maze-entry/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

You carry one small lamp. The walls move while you walk.

Find the pale-gold door at the far end of the maze. Your lamp lights only
a few cells around you; where you have been stays dimly visible, and the
corner map fills in as you explore. Every few seconds one wall grinds
open or shut somewhere in the maze — never trapping you, always rerouting
you. Deeper levels are bigger, darker, and shift faster.

- **Move:** WASD / arrow keys, hold the mouse to walk toward it, or drag
  on touch (virtual joystick)
- **P / Esc** pause · **R** restart level · **M** mute · **F** fullscreen
- Timed and counted: level time, steps, and walls moved are on the HUD;
  best time per level is kept in localStorage
- Sound is generated live with WebAudio — a low drone, wandering wind, a
  heartbeat that quickens as the next wall shift nears, and rare
  dissonant bells. No audio files, no network, no libraries.

Open `game/index.html` in any desktop browser, or serve the folder:
`node serve.ts` then http://localhost:8080

Entry for the make.fun "best maze game" bounty
(`best-maze-game-20261212-1200`). MIT licensed.
