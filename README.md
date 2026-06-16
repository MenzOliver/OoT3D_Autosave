# OoT3D Autosave Mod

A quality-of-life autosave mod for *The Legend of Zelda: Ocarina of Time 3D*.

This mod automatically saves after certain scene/loading transitions, including area transitions and some cutscene/load events. It was made to reduce progress loss when playing OoT3D, especially for players who often forget to save manually :P.

## Features

- Automatically saves after scene/loading transitions
- Helps prevent progress loss
- Works as a lightweight IPS patch
- Optional FreeCam compatibility using IPS Safe Merger

## Compatibility

Tested on:

- USA/EUR version
- Citra
- 3DS

## FreeCam Compatibility

This mod can also be used together with OoT3D Standalone Free Cam by merging both `code.ips` patches with IPS Safe Merger:

How it works:

1. Download [Roberto-Nessy’s FreeCam mod](https://github.com/Roberto-Nessy/OoT3D_Standalone_Free_Cam)
2. Download this Autosave mod
3. Open [IPS Safe Merger](https://ipssafemerger.vercel.app/)
4. Upload the FreeCam `code.ips` and the Autosave `code.ips`
5. Click **Check & Merge**
6. If no conflicts are found, download the generated `code.ips`.
7. Use the generated `code.ips` together with FreeCam’s `exheader.bin`

## Installation

1. Open the game’s mod folder in Citra.
2. Place `code.ips` in the mod folder.
3. Launch the game.

## Warning

Please back up your save before using this mod.

Manual saving is still recommended before major progression points.

<br>
<br>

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

- Roberto-Nessy, creator of OoT3D Standalone Free Cam.
- The OoT3D modding and emulation communities.
- The Citra community.
- The reverse engineering and Ghidra communities.
- Everyone documenting 3DS modding workflows.

## Disclaimer

This is an unofficial fan-made patch.

*The Legend of Zelda: Ocarina of Time 3D* is owned by Nintendo.

This project does not include any copyrighted game files. You must provide your own legally obtained copy of the game.
