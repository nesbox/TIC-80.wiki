<!-- to resize -->
![logo](https://user-images.githubusercontent.com/13716824/93653165-a3560b00-fa0f-11ea-880b-550c7184ecbc.png)
# TIC-80 tiny computer

**TIC-80** is a **FREE** and **OPEN SOURCE** fantasy computer for making, playing and sharing tiny games:
**[https://tic80.com](https://tic80.com)**

Built-in development tools include code, sprite, map, sound and music editors. Along with the command line tools this provides everything you need to create a mini retro game. Once your game is finished you can export it to a cartridge file, which can be stored and uploaded to the [TIC-80 website](https://tic80.com/). Alternatively, it can be packed into a stand-alone player that works on all popular platforms and can be distributed as you wish.

To make a retro styled game, the whole process of creation takes place under some technical limitations:

|| Specifications |
| --- | --- |
| Resolution | 240x136 pixel [display](display#coordinate-system) |
| Color | 16 color [palette](palette) (chosen from 24-bit colorspace) |
| Input | 4 gamepads with 8 buttons / mouse / keyboard |
| Sprites | 256 foreground sprites and 256 background tiles (8x8 pixel, 4bpp; more at lower [BPP](Bits-Per-Pixel)) |
| Map | 240x136 tiles (ie, 1920x1088 pixels) |
| Sound | 4 channels (with editable waveform envelopes) |
| Code | 64KB of source per bank (512KB with the 8 banks of the [PRO version](pro-version)) or 256KB compiled `BINARY` |
| Memory | 96KB of addressable RAM (80KB + 16KB of [VRAM](ram)); a second 16KB VRAM bank is available through [vbank](vbank) |
| Bankswitching |  Up to 8 [banks](Bankswitching) in cart ([PRO version](pro-version) only) |


### Table of Contents

- [Console](#console)
- [Code Editor](#code-editor)
- [Sprite Editor](#sprite-editor)
- [Map Editor](#map-editor)
- [SFX Editor](#sfx-editor)
- [Music Editor](#music-editor)
- [Supported Platforms](#supported-platforms)
- [Binary Downloads](#binary-downloads)
- [Nightly Builds](#nightly-builds)
- [Pro Version](#pro-version)
- [Forks](#forks)
- [Translators](#translators)


## Console

![demo_console_v1 1](https://github.com/nesbox/TIC-80/assets/26139286/765a7d2d-1e38-4451-af3e-266608c7bfca)

The Console provides a command line interface to many common commands such as changing folders, creating and saving cartridges, etc. It's similar to the terminal found on desktop operating systems but specifically tailored to TIC-80 development.    Type `help` to get started or review the [full list of commands](Console#available-commands).

- For those operating systems that support it, tab completion and command history is available.

[Learn more about the Console](Console).

The studio's own actions are in the [menu bar](Menu-Bar) at the top of every editor.



## Code Editor

![demo_code_editor_v1 1](https://github.com/nesbox/TIC-80/assets/26139286/a6663f6a-3ba6-41e9-932e-a62896906f75)

TIC-80 includes a powerful built-in code editor to assist with game development. It's entirely possible to design, code, and maintain a game without ever leaving the TIC-80 environment.

TIC-80 supports [multiple scripting languages](https://github.com/nesbox/TIC-80/wiki/supported-languages), including:
  * [Lua](https://www.lua.org)
  * [MoonScript](https://moonscript.org)
  * [YueScript](https://yuescript.org)
  * [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
  * [Fennel](https://fennel-lang.org)
  * [Scheme](https://www.scheme.org/)
  * [Squirrel](http://www.squirrel-lang.org)
  * [Ruby](https://www.ruby-lang.org/en/)
  * [Wren](http://wren.io/)
  * [Janet](https://janet-lang.org/)
  * [Python](https://www.python.org/)
  * [MiniScript](https://miniscript.org/)
  * [Gravity](https://marcobambini.github.io/gravity/#/README)
  * [Forth](https://forth-standard.org/)

It's also easy to use an [external editor](external-editor) such as VS Code, Atom, etc. if that is your preference.

Before getting started you may want to [learn more about the code editor](Code-Editor) or review our detailed [API Reference](API).


## Sprite Editor

![demo_sprite_editor_v1 1](https://github.com/nesbox/TIC-80/assets/26139286/e18336a1-0574-4b34-9846-11f6e34e34ef)

The Sprite Editor allows editing of two 128x128 pixel sprite sheets, one for the foreground and one for the background.  The terms 'sprite' and 'tile' are sometimes used interchangeably, although 'tile' usually refers to background sprites that make up a game's map.

- 256 foreground sprites and 256 background tiles (each 8x8 pixels)
- Includes brush, select, move, fill, flip, rotate and other tools
- Edit a 8x8, 16x16, 32x32, or 64x64 segment at once
- Edit your game's starting [palette](palette) colors

Sprite and tiles are usually rendered to the screen using the [spr](spr) and [map](map) API functions.

[Learn more about the Sprite Editor](sprite-editor).

## Map Editor

![Map Editor Demo](https://user-images.githubusercontent.com/1101448/105969223-11cf6780-6099-11eb-9dbb-48609c43c568.gif)

[Learn more about the Map Editor](Map-Editor).

## SFX Editor

![SFX Editor Screen Capture](https://user-images.githubusercontent.com/13716824/125197918-9254df80-e257-11eb-8a20-645b4278d00f.png)


TIC-80 allows up to 64 sound effects which can also be used as instruments in the [Music Editor](Music-Editor). The [sfx](sfx) API allows for playing individual sound effects.

[Learn more about the SFX Editor](SFX-Editor).

## Music Editor

![Music Editor Screen Capture](https://user-images.githubusercontent.com/13716824/125197909-8a953b00-e257-11eb-9f61-455d8f927285.png)

The built-in editor makes it easy to compose and edit a soundtrack for your game, with the ability to store up to 8 separate pieces of music.

[Learn more about the Music Editor](Music-Editor).



## Supported Platforms

TIC-80 is written in C and C++. The default desktop and web system layer is [sokol](https://github.com/floooh/sokol); the Nintendo Switch and FreeBSD use SDL2, the 3DS and bare-metal Raspberry Pi have their own native layers, and Android ships both SDL and sokol builds. Scripting runtimes are optional at build time, so a build can be as small as a Lua-only player.

Native builds are available for:

- HTML5 (WebGL and WebGPU players)
- Windows (x64)
- Linux (x64 and arm64; both draw through GLES)
- macOS (Apple Silicon and Intel; an optional native Metal backend is also available)
- Android
- FreeBSD
- Raspberry Pi (bare metal)
- Nintendo 3DS
- Nintendo Switch
- Tanmatsu / Konsool badges (ESP32-P4)
- libretro handhelds (see the [Handheld Support](Handheld-Support) page)

Native versions of TIC support [command line arguments](command-line-arguments) when called from the command line or other programs (such as an [external editor](external-editor)).

There is no iOS or tvOS build in the releases: the native Apple backend is macOS only, and the community forks below were built from much older versions.

- 0.60.3: https://github.com/brunophilipe/TIC-80
- 0.45.0: https://github.com/CliffsDover/TIC-80


## Binary Downloads
You can download compiled versions for the major operating systems directly from our [releases page](https://github.com/nesbox/TIC-80/releases).

## Nightly Builds
These can be downloaded from our [nightly builds](https://nightly.link/nesbox/TIC-80/workflows/build/main) page or the [Github Actions](https://github.com/nesbox/TIC-80/actions?query=branch%3Amain) page.


## Pro Version
To help support TIC-80 development, we have a [PRO Version](PRO-Version).
This version has a few additional features and can be purchased from [our Itch.io page](https://nesbox.itch.io/tic80).

Users who can't afford to buy the PRO version can easily [build](https://github.com/nesbox/TIC-80#build-instructions) it from the source code. (`cmake .. -DBUILD_PRO=On`)


## Forks

There is a fork of TIC-80 that supports game scripting with the Brainfuck language. See https://github.com/lolbot-iichan/TIC-80/wiki for details and samples.

There is a fork of TIC-80 that supports exercises within Lua (with multiple unit tests, progress save, and other features) to help with teaching programming and game development. This university project was renamed 'FEUP-8' and can be found here [afonsojramos/feup-8](https://github.com/afonsojramos/feup-8/).

There is a fork of TIC-80 made for byte jams and byte battle sessions where you have an `fft()` function available returning you fast fourier transformation values responding to the audio playing on your desktop. It can be found here [aliceisjustplaying/TIC-80](https://github.com/aliceisjustplaying/TIC-80).


## Translators

* Chinese translation              : [GitHub @Ark2000](https://github.com/Ark2000/TIC-80/blob/master/README.md)
* Brazilian Portuguese translation : [GitHub @h3nr1ke](https://github.com/h3nr1ke/TIC-80/blob/master/README.md)
