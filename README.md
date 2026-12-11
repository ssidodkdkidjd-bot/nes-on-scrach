# NES on Scratch: Loader v12

An editable NES emulator built from standard Scratch blocks and the built-in Pen extension. Open the `.sb3` in Scratch or TurboWarp. TurboWarp is recommended for better speed and sound.

**AI disclosure:** This emulator and its ROM converter were made entirely with AI.

## Play

1. Open `NES_in_Scratch_loader_v12.sb3` in Scratch or TurboWarp and click the green flag.
2. Open `NES_ROM_to_Hex_v7.html` in a browser. Select your own uncompressed `.nes` file (up to 1 MiB). Copy the hex or download it as a text file. The converter runs offline and does not upload anything.
3. Name the game, paste the hex into the loader, and press Enter. The download starts with an empty library. Keep the old `.sb3` and re-add your ROMs when upgrading.
4. Save the `.sb3` after changing the library. Don't share a saved project that contains your ROMs.

| NES controls | Player 1 | Player 2 |
|---|---|---|
| Direction pad | Arrow keys | W/A/S/D |
| A / B | Z / X | K / J |
| Start / Select | Enter / Space | T / G |

Player 2 works with games that read a second NES controller. These are keyboard controls, not touch controls or gamepad support.

While playing, press **P** to pause or resume, **F** to step one frame while paused, **R** to restart from power-on, **U** to mute or unmute, and **M** to return to the library.

In the library, enter a game number to play. Use **A** to add, **N** or **P** to page, **I** plus the game number (like `I2`) to inspect the cartridge header, **R** plus the number to rename, **D** plus the number to delete after confirmation, or **H** for help.

## Cartridge support

Loader v12 adds 13 mapper IDs: 15, 38, 46, 58, 61, 72, 92, 101, 107, 133, 145, 177 and 241. The 50 accepted IDs are:

0, 1, 2, 3, 4, 7, 9, 10, 11, 13, 15, 30, 32, 33, 34, 38, 46, 58, 61, 65, 66, 69, 70, 71, 72, 75, 78, 79, 87, 88, 89, 92, 93, 94, 97, 101, 107, 113, 133, 140, 145, 146, 152, 154, 177, 180, 184, 206, 232 and 241.

Mapper 61 includes NES 2.0 submapper 1. Mapper 133 handles the Sachen 72008 latch variant. Mapper 177 handles default mirroring control with one 8 KiB work RAM bank. Mapper 241 covers basic BNROM-style banking. Mapper 15 permits always-writable CHR RAM and work RAM for mapper hacks. Jaleco 72/92 speech and educational cartridge speech are not emulated. NTSC timing only; no battery-backed or flash save persistence.

Mapper 69 retains three Sunsoft 5B voices mixed with the four base NES audio channels. The playback is sample-based, and audio can stutter in stock Scratch. It is not cycle-accurate. No DPCM playback.

## Test scope and source

The new mapper tests use generated cartridges with recognizable data in each bank, CPU boot markers, and no game data. They verify boot, mapped reads, mapper writes, and reset in the stock Scratch VM and compiled TurboWarp. The two controller ports were checked for independent serial reads. Actual browser audio output was checked in both editors. Tests do not establish commercial compatibility, cycle accuracy, or mobile support.

The `.sb3` is the complete editable source. `scratch-project-v12.json` is the same project data extracted for reading. No ROMs are included.
