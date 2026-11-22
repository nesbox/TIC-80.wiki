# Menu bar

The studio's menu bar sits at the top of every editor. It replaced the per-editor toolbar in 1.4. The **game menu** that opens while a cart runs is a different thing; see [TIC-80 Menu](TIC%E2%80%9080-Menu).

The first title is the current app (its icon and name) and opens the app switcher: CODE, SPRITE, MAP, SFX, MUSIC, CONSOLE, SURF and GAME MENU. `EDIT` follows it, then `MENU`, which holds the actions of the editor you are in. The PRO `BANK` menu comes next, and the TIC-80 menu sits on the right. In compact mode `MENU` becomes an overflow icon.

## Keyboard

* `F10` focuses the bar and opens the TIC-80 menu; `F10` again closes it.
* `←`/`→`, `Home`/`End`, `PageUp`/`PageDown` move through titles, rows and submenus.
* `Enter` or `Space` runs the selected item.
* `ESC` steps back one level: submenu → popup → bar focus → editor.

The pointer opens the same menus; a popup that is open owns the pointer until it closes.

## TIC-80 menu

| Item | Shortcut | What it does |
|---|---|---|
| NEW | | Creates a cart from the selected language's demo (the submenu lists the runtimes) |
| RUN | CTRL+R | Runs the current project |
| RESUME | | Resumes a paused run |
| SAVE | CTRL+S | Saves the cart under its current name |
| EXPORT | | Asset and game export submenu, see [export](export) |
| CAPTURE | | SCREENSHOT (F8) and RECORD GIF (F9) |
| OPTIONS | | CRT MONITOR (F6), FULLSCREEN (F11), INTEGER SCALE, AUTOHIDE MENU, COMPACT BAR, SAVE SURF CARTS |
| HELP | | The `help` topics: version, welcome, spec, ram, vram, commands, api, fill, keys, buttons, startup, hotkeys, terms, license |
| QUIT | CTRL+Q | Leaves TIC-80 |

`RESUME` is enabled only while a paused run is still in the core, and `SAVE` only once the cart has a name.

## EDIT menu

UNDO (`CTRL+Z`), REDO (`CTRL+Y`), CUT (`CTRL+X`), COPY (`CTRL+C`) and PASTE (`CTRL+V`) act on the active editor. In compact mode the clipboard actions are pinned to the bar.

## App menus

The `MENU` title holds the items of the active editor:

### CODE
FIND (`CTRL+F`), GOTO (`CTRL+G`), BOOKMARKS (`CTRL+B`), OUTLINE (`CTRL+O`), TINY FONT (`ALT+F`, VI mode), SHADOW (`ALT+S`, VI mode), LINES (`ALT+L`), SIDEBAR, STATUSBAR, MINIMAP, and the EDITOR options submenu.

The EDITOR submenu holds TAB SIZE 1/2/4/8, MODE AUTO/TABS/SPACES and KEY STANDARD/EMACS/VI.

### SPRITE
TILES/SPRITES (`TAB`), TOOLS, TILESET, PALETTE, CANVAS and BRUSH.

* TOOLS: BRUSH (1), PICKER (2), SELECT (3), FILL (4), FLIP HORZ (5), FLIP VERT (6), ROTATE (7), ERASE (8), FLAGS
* TILESET: 4BPP/2BPP/1BPP and PAGE 1-4
* PALETTE: VBANK0/VBANK1, COLORS, and the presets SWEETIE 16, PICO-8, DB16, ENDESGA 16, C64, PASTEL POP, WOODSPARK and SHINY 16
* CANVAS: 8x8, 16x16, 32x32, 64x64
* BRUSH: 1x1…4x4, and SYM H (`H`) / SYM V (`V`)

### MAP
DRAW (1), DRAG MAP (2), SELECT (3), FILL (4), TILESET, GRID (`` ` ``), RANDOM (`R`), SHOW TILES (`SHIFT`), WORLD MAP (`TAB`).

The TILESET submenu has TILES/SPRITES, 4BPP/2BPP/1BPP and PAGE 1-4.

### MUSIC
PIANO/TRACKER, FOLLOW (`CTRL+F`), LOOP, SUSTAIN, PLAY FROM NOW (`SHIFT+ENTER`), PLAY FRAME (`ENTER`), PLAY TRACK (`SPACE`), RESET TRACK (`SHIFT+SPACE`), STOP (`SPACE`).

The PIANO/TRACKER choice is remembered in `options.json` as `musicTracker`.

### SFX
The SFX editor has no app-specific menu; its instrument actions live in the EDIT menu and on the editor's own buttons.

## BANK menu (PRO)

BANK 0…7 switches the active memory bank; CHAIN makes a bank switch apply to every editor at once. See [Bankswitching](Bankswitching).

## Compact mode and autohide

**COMPACT BAR** in OPTIONS turns the titles into editor icon tabs with the EDIT actions pinned and a `MENU` overflow icon. **AUTOHIDE MENU** slides the bar away when the pointer leaves it. Both toggles are stored in `options.json` as `compactBar` and `autohide`.
