The purpose of this web page is to guide beginners toward the right tools and information, making it accessible for those discovering programming while also offering valuable insights for developers.  
Please note that this is not a tutorial; for a step-by-step approach, you can refer to [this tutorial](https://github.com/nesbox/TIC-80/wiki/A-step-by-step-introduction-to-TIC-80,-Part-1---The-Default-Cart) or explore [other tutorials](https://github.com/nesbox/TIC-80/wiki/tutorials).

## Display
TIC-80 has a native screen resolution of 240 pixels wide by 136 pixels tall. The screen origin is at top-left, with x coordinates running left to right and y coordinates from top to bottom.

![Display_axes](https://github.com/nesbox/TIC-80/assets/26139286/617db129-ce13-4521-872a-fbecb146b2bb)

## Console Commands
Here are some essential console commands:

```plaintext
`new python`        Create a new cart using Python (works with lua, ruby, js, moon, fennel, scheme, squirrel, wren, wasm, janet, python).
`save mycart`       Save and name the cart as "mycart" (Hotkey: CTRL+S).
`run`               Run the cart (Hotkey: CTRL+R/ENTER).
`folder`            Open the working directory.
`surf`              Open carts browser.
`eval`              Execute provided code.
```

[Find more console commands here.](https://github.com/nesbox/TIC-80/wiki/Console)

#### Example of `eval` Usage
To log the results use [trace](trace):

![video9](https://github.com/nesbox/TIC-80/assets/26139286/4772f0c2-f5b9-4d4c-ada7-4ee0aed585d9)

*Note*: Run a cart first to launch the virtual machine; otherwise, `eval` will output an empty string no matter what you do.

## Code
At the core of every game is a loop that updates the game and renders new frames. In TIC-80, this is managed by the `TIC()` function:

```lua
-- # Code outside TIC() runs once at program start.
-- Declare variables, functions, initialize

function TIC()
    -- # Code inside TIC() runs ~60 times per second.
    -- Handle inputs, update game state

    cls() -- Clear the screen
    -- Render graphics, characters, objects, backgrounds, etc.
end
```
Note: Not clearing the screen at every frame can result in [annoying artifacts](https://github.com/nesbox/TIC-80/issues/1911).

#### Debugging
Use [trace](https://github.com/nesbox/TIC-80/wiki/trace) in your code for debugging:
```lua
trace("x = "..x) -- Prints the value of x to the console
```

![trace_debugging_example](https://github.com/nesbox/TIC-80/assets/26139286/a0d2129e-89af-42f6-b3a1-44d460a20c15)

## Hotkeys
Useful hotkeys:

```plaintext
ESC                 Switch between console/editor or open menu while in-game.
ESC+F1              Switch to editor while in-game.
F1/F2/F3/F4/F5      Show code/sprite/map/sfx/music editor.
CTRL+R/ENTER        Run cart.
CTRL+S              Save cart.
```

[Find more hotkeys here.](https://github.com/nesbox/TIC-80/wiki/Hotkeys)

## Resources
Explore TIC-80 on the [wiki](https://github.com/nesbox/TIC-80/wiki), along with several [tutorials](https://github.com/nesbox/TIC-80/wiki/tutorials). Additionally, you can use the `help` command in the console.  

![help_example](https://github.com/nesbox/TIC-80/assets/26139286/0ad70564-b389-4a29-974a-29e46497d2b2)

You can start by learning about [print](https://github.com/nesbox/TIC-80/wiki/print), [spr](https://github.com/nesbox/TIC-80/wiki/spr), and [btn](https://github.com/nesbox/TIC-80/wiki/btn) to understand the [Hello World cartridge](https://github.com/nesbox/TIC-80/wiki/hello-world).

If you struggle to find something on the wiki use github search bar choosing "Wikis" filter.

### Questions
If you have specific questions, you can find assistance on the [discord](https://discord.gg/HwZDw7n4dN), which is an active community, or on [itch.io](https://nesbox.itch.io/tic80/community) and [github](https://github.com/nesbox/TIC-80/discussions).

### Lua
To quickly grasp the basics of Lua, [this tutorial](https://tylerneylon.com/a/learn-lua/) serves as an excellent introduction, if you already know programming.

### Cheatsheet
Here is a [cheatsheet by Skye Waddell](https://skyelynwaddell.github.io/tic80-manual-cheatsheet/).
