# NES on Scrach

A NES (Nintendo Entertainment System) emulator written entirely in Scratch, playable in Scratch and TurboWarp.

## Files

- `NES_in_Scratch_loader_v9.sb3` — the emulator. Open it in TurboWarp (turbowarp.org) or Scratch. This is the full editable project; `scratch-project.json` is the same project's extracted Scratch source (blocks, variables and lists) for reading the code on GitHub.
- `NES_ROM_to_Hex_v5.html` — offline converter that turns a local `.nes` ROM file into the hex text the loader's "add game" prompt accepts. Runs fully in the browser; ROMs never leave your device.

## Supported mappers (37 IDs)

0, 1, 2, 3, 4 (MMC3), 7, 9 (MMC2), 10 (MMC4), 13, 30, 32, 33, 34, 65 (Irem H3001), 66, 69 (Sunsoft FME-7), 70, 71, 75 (VRC1), 78, 79, 87, 88, 89, 93, 94, 97, 113, 140, 146, 152, 154, 180, 184, 206, 232.

## How to use

1. Open the `.sb3` in TurboWarp.
2. Press the green flag, then `A` to add a game: run the converter HTML, pick a local `.nes` file (up to 1 MiB), and paste the hex it produces.
3. Type a game's number to play, `M` for the menu, `D<n>` to delete game n.
4. Save the project (File > Save to your computer) to keep your game library.

Controls: arrows = D-pad, Z = A, X = B, Enter = Start, Space = Select, U = mute.

## Notes

- No game ROMs are included. Add your own dumps locally with the converter.
- MMC2/MMC4 and MMC3 timing is approximate; mapper 65/69 IRQs fire on CPU instruction boundaries. Individual games may glitch.
- No Sunsoft 5B expansion audio, no mapper 30 flash saves, no battery save persistence.
