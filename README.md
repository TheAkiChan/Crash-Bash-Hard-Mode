# Crash Bash Hard Mode

A patch for **Crash Bash (PS1)** that boosts Adventure Mode's difficulty by locking every internal AI setting to its hardest possible value across all trophies, gems, crystals, relics, and bosses.

It also removes the pity mechanic where retrying a Trophy match or Boss fight makes the AI easier.

Specifically, the 3 internal settings locked across all levels are:
* `QUALITY = 0x20` (max AI reaction/skill)
* `AI TARGET FACTOR = 0x00` (bots ignore each other)
* `HUMAN TARGET FACTOR = 0x20` (bots focus the player)

## Setup
1. Acquire a clean `.bin` dump of the North American (**NTSC-U**) retail release of *Crash Bash* (`SCUS-94570`).
2. Patch the `.bin` with the provided `.xdelta` file using an online patcher like [xdelta-wasm](https://github.io) or [Delta Patcher](https://romhacking.net).
3. Put the patched `.bin` and the provided `.cue` in the same folder with matching filenames (e.g., `Crash Bash Hard Mode.bin` and `Crash Bash Hard Mode.cue`).
4. Boot the `.cue` in a PS1 emulator (I recommend [DuckStation](https://duckstation.org)).
