# Controls

TIC-80 supports four gamepads with eight buttons each, plus the mouse and the keyboard. A cart reads them with [btn](btn)/[btnp](btnp)/[btnr](btnr) for the gamepad, [key](key)/[keyp](keyp)/[keyr](keyr) for the keyboard and [mouse](mouse) for the pointer.

## Default keyboard mapping

Player 1's keyboard mapping is:

| Action | Key (QWERTY) |
|:------:|:------------:|
| Up     | Up Arrow     |
| Down   | Down Arrow   |
| Left   | Left Arrow   |
| Right  | Right Arrow  |
| A      | Z            |
| B      | X            |
| X      | A            |
| Y      | S            |

The full button ID table for all four players is on the [Key Map](Key-Map) page.

## Changing the mapping

Open the game menu with ESC (or the `menu` command), choose **OPTIONS**, then **SETUP GAMEPAD**, and pick the player's tab. Use **SAVE MAPPING** to keep the layout after closing TIC-80; **CLEAR MAPPING** and **RESET TO DEFAULTS** are next to it. The mapping is stored in `options.json`.

## Android and touch builds

The on-screen gamepad and keyboard are shown according to the cart's `input` [metadata](Cartridge-Metadata#the-input-tag) tag. The on-screen pad feeds player 1. On the sokol Android builds, physical gamepads are read as well, and a hardware keyboard goes through the same key bindings as on desktop.

See [Hotkeys](Hotkeys) for the studio itself (editor switching, run, save, etc.).
