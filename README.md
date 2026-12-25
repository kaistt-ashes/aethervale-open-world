# aethervale-open-world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/kaistt-ashes/aethervale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/kaistt-ashes/aethervale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Aethervale is a complete open-world browser game in one self-contained HTML file: six biomes, a living village with NPCs, a day-night cycle, changing weather, creatures, a six-quest story ending in a boss fight, collectibles, a minimap, procedural sound, and saved progress. No assets, fonts, libraries, or network requests; everything is generated in code and it works fully offline.

## Run it

Open `game/index.html` directly in any modern browser, including as a local `file://` page. No build step and no server are required. The make.fun hand-in program is `main.ts` at the repository root; it copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored kit library in `vendor/makefun-game.ts`.

## Controls

| Action | Keyboard / mouse | Touch |
| --- | --- | --- |
| Move | `W A S D` or arrow keys | Virtual joystick |
| Sprint | Hold `Shift` (uses stamina) | `RUN` toggle |
| Attack | `Space`, `J`, or click | `ATK` |
| Talk / interact / open chest | `E` | `TALK` |
| Pause | `P` or `Esc` | Pause button |
| Sound on/off | `M` | — |

## What's in the world

- A freely explorable 4200 × 4200 map with a smooth lookahead camera, screen shake, particles, and floating combat text.
- Six biomes: meadow, pine forest, snowfields, desert, swamp, and the Mirror Lake with a sandy shore. Deep water blocks you; shallows slow you down.
- A village with seven houses, paths, and eight wandering villagers including Elder Mira. Resting in the village slowly restores health.
- A full day-night cycle with golden dawn and dusk, stars, fireflies, glowing windows, and warm light around the player at night.
- Changing weather: clear skies, rain, mist, petal breezes, and snow in the snowfields.
- Biome-tinted slimes that chase and attack, fleeing rabbits, and birds overhead.
- A six-quest story with tracker and edge-clamped marker, XP and levels, coins, hidden chests, and a Stone Golem boss with a telegraphed slam.
- Health, stamina, and XP HUD, live minimap, clock, weather and biome display, start/pause/victory screens, procedural WebAudio sound after first interaction, and progress saved in `localStorage`.

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-open-world-game-20261224-0000).</sub>
