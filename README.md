# OoT3D Autosave

A quality-of-life autosave mod for **The Legend of Zelda: Ocarina of Time 3D**.

This mod automatically saves after certain scene/loading transitions, including area transitions and some cutscene/loading events. It was made for players who often forget to save manually and want extra protection against progress loss.

## Current Status

This project is functional, but still considered experimental.

Currently tested:

* USA version
* Title ID: `0004000000033500`
* Citra
* Save file loaded from slot 1 and slot 2
* Area transitions
* Some cutscenes/loading transitions

Not currently tested:

* EUR version
* JP version
* Real 3DS hardware
* Every other ExeFS/code mod

Planned or possible future improvements:

* EUR/JP support
* More precise autosave conditions
* Better compatibility testing with other code mods
* Optional merged QoL builds, if permissions allow it

## Features

* Adds autosave after scene/loading transitions.
* Helps reduce progress loss when the player forgets to save manually.
* Works without replacing the ROM/CIA.
* Distributed as an IPS patch.
* Does not include copyrighted game files.

## Known Behavior

This mod does **not** save only when entering or leaving rooms.

It saves after certain scene/load completions. This includes normal area transitions, but may also include some cutscenes or other loading events.

This is expected behavior for the current version.

## Important Warning

Back up your save before using this mod.

This mod modifies the game executable through a `code.ips` patch. It may conflict with other mods that also modify `code.bin`, `code.ips`, or ExeFS files.

Manual saving is still recommended before important progression moments.

## Compatibility

### Supported

| Version | Title ID           | Status |
| ------- | ------------------ | ------ |
| USA     | `0004000000033500` | Tested |

### Not Yet Supported / Untested

| Version | Title ID           | Status   |
| ------- | ------------------ | -------- |
| JP      | `0004000000033400` | Untested |
| EUR     | `0004000000033600` | Untested |
| KOR/TWN | Unknown            | Untested |

## How to Install

### Citra

1. Make a backup of your save file.
2. Open Citra.
3. Right-click **The Legend of Zelda: Ocarina of Time 3D**.
4. Select **Open Mods Location**.
5. Place `code.ips` in the mod folder for the game.

Recommended structure:

```txt
0004000000033500/
└─ code.ips
```

If your emulator setup expects ExeFS patches inside an `exefs` folder, use:

```txt
0004000000033500/
└─ exefs/
   └─ code.ips
```

Use only one structure at a time.

### Real 3DS / Luma3DS

Real hardware is currently untested.

The expected Luma3DS path for the USA version would likely be:

```txt
/luma/titles/0004000000033500/code.ips
```

You would also need game patching enabled in Luma3DS.

Use on real hardware at your own risk and only after backing up your save.

## Compatibility With Other Mods

This mod changes the game code.

It may conflict with mods that include:

* `code.ips`
* `code.bin`
* ExeFS patches
* custom executable patches

RomFS-only mods, such as texture or text replacements, are less likely to conflict.

If two mods both modify the game code, they should usually be merged into a single patched `code.bin` or a properly combined IPS patch.

## FreeCam Compatibility

A private merged build with **OoT3D Standalone Free Cam** was tested successfully for personal use.

However, the FreeCam mod is a separate project made by Roberto-Nessy. A public combined release will only be provided if permission is granted by the original FreeCam author.

Until then, this release only includes the standalone autosave patch.

Original FreeCam project:

```txt
Roberto-Nessy/OoT3D_Standalone_Free_Cam
```

## Files Included

This release should include:

```txt
code.ips
README.md
```

This release should **not** include:

```txt
code.bin
ROM files
CIA files
3DS files
save files
game dumps
```

## How It Works

The mod hooks into the game after certain scene/loading operations finish, then calls the game’s normal save routine.

A safety check is included to avoid saving during the initial boot/menu loading state.

## Recommended Testing After Installation

After installing, test on a copied save slot first.

Suggested test:

1. Copy your main save to another slot.
2. Load the copied save.
3. Use or consume an item.
4. Enter or leave an area.
5. Close the game without manually saving.
6. Reopen the game and confirm the change was saved.
7. Confirm your main save still opens normally.

## Credits

Autosave mod research, patching, and testing by Pedro.

Special thanks to:

* Roberto-Nessy, creator of OoT3D Standalone Free Cam.
* The OoT3D modding and emulation communities.
* The Citra community.
* The reverse engineering and Ghidra communities.
* Everyone documenting 3DS modding workflows.

## Disclaimer

This is an unofficial fan-made patch.

The Legend of Zelda: Ocarina of Time 3D is owned by Nintendo.

This project does not include any copyrighted game files. You must provide your own legally obtained copy of the game.
