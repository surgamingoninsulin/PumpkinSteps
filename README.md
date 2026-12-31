# PumpkinSteps

A footsteps mod for **Pumpkin Days** (Pumpkin Online), made for [PumpkinLoader](https://github.com/surgamingoninsulin/PumpkinLoader).

Every step plays a sound that matches the ground under the player: stone, grass, wood, sand, snow, gravel or cloth. The sound is picked at random and the same file never plays twice in a row.

This is a content mod, so it has no DLL. It only holds a `content.json` and sound files, and PumpkinLoader's footsteps system plays them.

| | |
|---|---|
| Mod version | 1.0.0 |
| PumpkinLoader | 0.7.0 or newer |
| Pumpkin Days | 1.0.6 |

## Install

**Easy:** open `PumpkinLoader.exe` → **GET MODS** → pick **PumpkinSteps** → install.

**By hand:** download the zip from [Releases](../../releases) and unpack it into
`<game>\PumpkinOnline\Binaries\Win64\PumpkinLoader\Mods\PumpkinSteps\`
(the folder must hold `mod.json`, `content.json` and the `sounds` folder).

## How the sound is chosen

`content.json` checks these in order:

1. **Buildings:** inside a building, its `Floor` type is used. Rugs and carpets use the carpet sound, and stairs use the stair sound (found by name or by how you move).
2. **Outdoor stairs:** use `StairSound`, or their material.
3. **Surfaces:** keywords that are checked against the ground's name, top to bottom. The first match wins.
4. **Default:** used when nothing else matches.

New grounds are written to `PumpkinLoader.log` once. Type `ground` in the PumpkinLoader console to see the ground you stand on.

## Add your own sounds

- Each sound type is a folder in `sounds/` (`sounds/stone/`, `sounds/grass/`, and so on), with `.ogg` files inside.
- Add more `.ogg` files to a folder to get more variety.
- To add a new type, make a new folder and use its name in `content.json`.

## License

GPL-3.0, see [LICENSE](LICENSE). Fan-made; not affiliated with the Pumpkin Days developers.
