`menu` or press Escape while in-game.

Prior to 1.2, the menu could be disabled by toggling `DEV MODE` in the menu. As of version 1.2, this mode is context-dependent: a game started from `Ctrl+R` (`Cmd+R` on Mac) or `run` exits the game and returns to the editor/console, and when launched directly (or on the web), Escape pauses the game and opens the menu.

The studio's own menu is the [menu bar](Menu-Bar); this page is the in-game pause menu.

# Description

![TIC80_menu_demo](https://github.com/nesbox/TIC-80/assets/26139286/a674d92d-92aa-4ee5-a42d-b41dcdcef123)

The TIC-80 menu is composed of the following options:

* **GAME MENU** is specific to the running game, it appears if the running game uses the [MENU](MENU) callback with `menu` tag in the [metadata](Cartridge-Metadata).
* **RESUME GAME**
* **RESET GAME**
* **CLOSE GAME** returns to where the run came from — the editor, SURF, or the home screen. You can also switch from game to the code editor with **ESC+F1** ([hotkey](https://github.com/nesbox/TIC-80/wiki/Hotkeys#navigation)).
* **OPTIONS** offers several configuration choices for TIC-80, detailed below.
* **QUIT TIC-80**

## OPTIONS
* **CRT MONITOR** turns on the CRT (Cathode-Ray Tube) filter for a retro look. Note: The CRT filter does not show on the TIC-80 screen capture GIFs, or when SOFTWARE_RENDERING option of the [config file](https://github.com/nesbox/TIC-80/wiki/config#others) is set to `true`.
* **VSYNC** aligns your game's graphics with your screen's refresh rate, preventing tearing and flickering. With Vsync on, your game waits for the screen to start refreshing, then displays a complete frame, ensuring smoother visuals. It is absent from the sokol builds, which always use vsync.
* **FULLSCREEN** enables full screen.
* **INTEGER SCALE** - If set to ON, the TIC-80 screen size can only be a multiple of 240×136 pixels. Set it OFF for small screens like playing on smartphones to use the full screen. Default: OFF.
* **DRAW CACHE** - only in builds made with `BUILD_RENDER_CACHE`; caches draw calls to save CPU.
* **VOLUME** of the TIC-80 sounds. From 0 to 15. Default: 15.
* **SETUP GAMEPAD** - maps the pad to the [btn](btn) IDs, one tab per player. See [Key Map](Key-Map).

Editor settings are no longer in this menu. TAB SIZE, TAB MODE and KEYBIND MODE live in the [menu bar](Menu-Bar) under the code editor's **OPTIONS** submenu, and **SAVE SURF CARTS** (autosave) lives in the menu bar's TIC-80 > OPTIONS submenu.
