`save <cart>` Save cartridge to the local filesystem.  

## Parameters
Required:
* `<cart>` output cart name. `.tic` extension will be added if no extension is used.
    * Use `.png` file extension to save as a [png cart](https://github.com/nesbox/TIC-80/wiki/save#save-as-png-cart).
    * Use any scripting language extension (`.lua`, `.py`, `.rb`, `.js`, `.moon`, `.yue`, `.fnl`, `.nut`, `.wren`, `.janet`, `.scm`, `.ms`, `.fth`, `.gravity`, `.wasmp`) to save it as a text project for an [external editor](https://github.com/nesbox/TIC-80/wiki/External-Editor) [[PRO version](https://github.com/nesbox/TIC-80/wiki/PRO-Version)]. See [supported languages](https://github.com/nesbox/TIC-80/wiki/Supported-Languages) for the full list.

## Description
Save cartridge to the local filesystem.  
Hotkey: `CTRL+S`

## Text / project carts

A text cart is a source file with the code at the top and the binary resources appended as tagged comment sections: `TILES`, `SPRITES`, `MAP`, `WAVES`, `SFX`, `PATTERNS`, `TRACKS`, `FLAGS`, `SCREEN`, `PALETTE` and `LANG`. Edit the code above the sections; TIC-80 reads the rest back when the file is loaded. The compiled `BINARY` of a WASM cart is not part of the text project.

To load a project, use [load](load) — a `.lua`/`.py`/… file is recognized as a project, not only as plain code. See [external editor](External-Editor) for the workflow.

## Related commands

Use [load](load) command to load saved cartridge.

Use [export](export) command to export cartridge as native build, HTML or to export part of the data.

## Save as png cart

Save as a png cartridge for easy sharing.  
You can drag this cart to tic80.exe as an example:

![motion](https://github.com/nesbox/TIC-80/assets/26139286/7fe03dd1-4af7-420b-898b-369be200a567)

The cart data are stored in the chunk of the png file therefore you can create your own image too like https://github.com/nesbox/TIC-80/discussions/2549.
