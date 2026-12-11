# NES on scratch

A Nintendo Entertainment System emulator built with standard Scratch blocks and the built-in Pen extension. Open the editable `.sb3` in Scratch or TurboWarp. TurboWarp is recommended for speed.

**AI disclosure:** This emulator and its ROM converter were made entirely with AI.

## Start playing

1. Download `NES_in_Scratch_loader_v10.sb3` and `NES_ROM_to_Hex_v6.html` from the GitHub release.
2. Open the `.sb3` in Scratch or TurboWarp and click the green flag.
3. Open the converter HTML locally, select your own `.nes` file (up to 1 MiB), and copy the hex. The converter shows ROM details and can also save the hex as a text file. It doesn't upload anything.
4. Name the game, paste the hex when asked, then press Enter. In a non-empty library use `A` to add a game. Save the `.sb3` after adding, renaming or removing games so the changes survive reopening.

The v10 download starts with an empty library. Keep your old project and re-add your ROMs if you're moving to v10. Don't share a saved project that contains your ROMs.

## Controls

| During a game | Key |
| --- | --- |
| Direction pad | Arrow keys |
| NES A / B | `Z` / `X` |
| Start / Select | `Enter` / `Space` |
| Pause / resume | `P` |
| Step exactly one frame while paused | `F` |
| Restart from power-on without reloading the ROM | `R` |
| Mute / unmute | `U` |
| Return to library | `M` |

In the library, type a game number to play, `N` or `P` to change pages, `A` to add, `R` plus a game number to rename, `D` plus a game number to delete after confirmation, or `H` for help.

## Source and test scope

The v10 `.sb3` is the complete editable source, including Scratch blocks and project assets. `scratch-project-v10.json` holds those same blocks, variables, and lists for reading in GitHub. The converter is a single HTML file. No game ROMs are included.

The release was tested with synthetic cartridges in stock Scratch VM and compiled TurboWarp. All 37 mapper IDs booted a test cartridge; this does not establish compatibility for every commercial title. Mapper IDs: 0, 1, 2, 3, 4, 7, 9, 10, 11, 13, 30, 32, 33, 34, 65, 66, 69, 70, 71, 75, 78, 79, 87, 88, 89, 93, 94, 97, 113, 140, 146, 152, 154, 180, 184, 206 and 232.

Timing is NTSC; MMC2, MMC4 and MMC3 timing is approximate, and mapper 65/69 IRQs fire on CPU instruction boundaries. No battery-backed saves, UNROM 512 flash saves, or Sunsoft 5B expansion audio.
