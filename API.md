The Wiki includes a [Cheatsheet](Cheatsheet) for fast reference. You can also use `export help <file>` to export all help information (commands, API, keys, buttons, hotkeys and the RAM maps) into a markdown file.

## Callbacks

Callbacks are functions that your game defines and that TIC-80 calls automatically.  Every game at a minimum must define a `TIC` function.

* [TIC](TIC) - Called 60 times per second (60 FPS); the main update/draw callback. **Required.**
* [BOOT](BOOT) - Called once when your cartridge is first booted
* [MENU](MENU) - Handles the game menu items declared with the `menu` [metadata](Cartridge-Metadata) tag
* [BDR](BDR) - Called prior to each fullscreen scanline render (allowing for palette swaps, etc).
* [SCN](SCN) - *(deprecated as of 0.90, use `BDR(n)` instead)*
* [OVR](OVR) - *(deprecated since 1.0, use `vbank(1)` instead)*

### Sequencing

```
-- cartridge is booted
   BOOT()

-- frame begins (at 60 frames per second)

   TIC()
   OVR()
   BDR(0..143)

-- frame ends
```

`SCN` is not included in the above table because it has been deprecated. Use [BDR](BDR) instead of `SCN`.


## Functions

#### Drawing

* [circ](circ) - Draw a filled circle
* [circb](circb) - Draw a circle border
* [clip](clip) - Set the screen clipping region
* [cls](cls) - Clear the screen
* [elli](elli) - Draw a filled ellipse (0.90)
* [ellib](ellib) - Draw an ellipse border (0.90)
* [font](font) - Print a string using foreground sprite data as the font
* [line](line) - Draw a straight line
* [map](map) - Draw a map region
* [paint](paint) - Flood-fill a contiguous area (1.2)
* [pix](pix) - Get or set the color of a single pixel
* [print](print) - Print a string using the [system font](RAM#system-font)
* [rect](rect) - Draw a filled rectangle
* [rectb](rectb) - Draw a rectangle border
* [rrect](rrect) - Draw a filled rounded rectangle (1.4)
* [rrectb](rrectb) - Draw a rounded rectangle border (1.4)
* [spr](spr) - Draw a sprite or composite sprite
* [tri](tri) - Draw a filled triangle
* [trib](trib) - Draw a triangle border (0.90)
* [ttri](ttri) - Draw a triangle filled with texture
* [textri](textri) - *(deprecated as of 1.0, use `ttri` instead)*

The shape primitives (`line`, `rect`, `rectb`, `rrect`, `rrectb`, `circ`, `circb`, `elli`, `ellib`, `paint`, `tri`, `trib`) also accept a two-color fill pattern packed into the color word; see [Fill patterns](fill-patterns).

#### Input

* [btn](btn) - Get gamepad button state in current frame
* [btnp](btnp) - Get gamepad button state according to previous frame
* [btnr](btnr) - Check whether a gamepad button was released (1.4)
* [key](key) - Get keyboard button state in current frame
* [keyp](keyp) - Get keyboard button state relative to previous frame
* [keyr](keyr) - Check whether a keyboard key was released (1.4)
* [mouse](mouse) - Get XY and press state of mouse/touch

#### Sound

* [music](music) - Play or stop playing music
* [sfx](sfx) - Play or stop playing a given sound

#### Audio analysis

These functions need TIC-80 started with the `--fft` option. See [FFT](FFT).

* [fft](FFT) - FFT magnitude for a frequency range (amplified and peak-normalized)
* [ffts](FFT) - Smoothed FFT magnitude for a frequency range
* [fftr](FFT) - Raw FFT magnitude before amplification and normalization
* [fftrs](FFT) - Smoothed raw FFT magnitude
* [vqt](vqt) - Variable-Q Transform magnitude for one of 120 bins (1.3)
* [vqts](vqt) - Smoothed VQT magnitude (1.3)
* [vqtr](vqt) - Raw VQT value (1.3)
* [vqtrs](vqt) - Smoothed raw VQT value (1.3)
* [vqtw](vqt) - VQT magnitude with spectral whitening (1.3)
* [vqtsw](vqt) - Smoothed whitened VQT magnitude (1.3)
* [vqtrw](vqt) - Raw whitened VQT value (1.3)
* [vqtrsw](vqt) - Smoothed raw whitened VQT value (1.3)

#### Memory

* [memcpy](memcpy) - Copy bytes from one location in RAM to another
* [memset](memset) - Set sequential bytes in RAM to a given value
* [pmem](pmem) - Access or update the persistent memory
* [peek](peek) - Read a byte from an address in RAM
* [peek1](peek) - Read a single bit from an address in RAM (1.0)
* [peek2](peek) - Read two bit value from an address in RAM (1.0)
* [peek4](peek) - Read a nibble (4bit) value from an address RAM
* [poke](poke) - Write a byte value to an address in RAM
* [poke1](poke) - Write a single bit to an address in RAM (1.0)
* [poke2](poke) - Write a two bit value to an address in RAM (1.0)
* [poke4](poke) - Write a nibble (4bit) value to an address in RAM
* [sync](sync) - Copy [banks](bankswitching) of RAM (sprites, map, etc) to and from the cartridge
* [vbank](vbank) - Switch the 16kb of banked video RAM

#### Utilities

* [fget](fget) - Retrieve a sprite flag (0.80)
* [fset](fset) - Update a sprite flag (0.80)
* [mget](mget) - Retrieve a map tile at given coordinates
* [mset](mset) - Update a map tile at given coordinates

#### System

* [exit](exit) - Interrupt program and return to console
* [reset](reset) - Reset game to initial state (0.60)
* [time](time) - Returns how many milliseconds have passed since game started
* [tstamp](tstamp) - Returns the current Unix timestamp in seconds (0.80)
* [trace](trace) - Print a string to the Console
