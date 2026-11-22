`load <cart>` Load cartridge from the local filesystem.  
`load <cart> [ code | tiles | sprites | map | sfx | music | palette | flags | screen ]` Load data (sprites, map, etc) from an external cart to the already loaded cart.


## Parameters
Required:
* `<cart>` input cart name. `.tic` extension will be added if no extension is used. You can also load `.png` [carts](https://github.com/nesbox/TIC-80/wiki/save#save-as-png-cart) and text/project carts (`.lua`, `.py`, `.rb`, `.js`, `.moon`, `.yue`, `.fnl`, `.nut`, `.wren`, `.janet`, `.scm`, `.ms`, `.fth`, `.gravity`, `.wasmp`) [[PRO version](PRO-Version)].

Optional (1 max):
* `code | tiles | sprites | map | sfx | music | palette | flags` load [code](https://github.com/nesbox/TIC-80/wiki/Code-Editor), [tiles](https://github.com/nesbox/TIC-80/wiki/Sprite-Editor), [sprites](https://github.com/nesbox/TIC-80/wiki/Sprite-Editor), [map](https://github.com/nesbox/TIC-80/wiki/Map-Editor), [sfx](https://github.com/nesbox/TIC-80/wiki/SFX-Editor), [music](https://github.com/nesbox/TIC-80/wiki/Music-Editor), [palette](https://github.com/nesbox/TIC-80/wiki/Sprite-Editor), [flags](https://github.com/nesbox/TIC-80/wiki/Sprite-Editor) from input cart.
* `screen` load [cover image](https://github.com/nesbox/TIC-80/wiki/Cover-image) from input cart.

## Description
Load a cartridge from the local filesystem or load the data of an external cartridge to the currently loaded cart.

A text/project cart keeps the resources in tagged sections (`TILES`, `SPRITES`, `MAP`, `SFX`, `PATTERNS`, `TRACKS`, `SCREEN`, `PALETTE`, `LANG`, ...) after the code; `load` reads them together with the code. See [save](save#text--project-carts).

To load a code or image from an external file, use [import](import).
