### Cartridge Metadata

Metadata is simply a small block of tagged comments that provides additional information to TIC-80.  It's good practice to declare metadata at the  very top of your source code.

Example

```lua
-- title:  Worm
-- author: Bob Brown
-- desc:   A Clone of the classic Snake
-- script: lua

-- rest of your program goes here
```

_Note:_ If your code is in an external file, **dofile** must be placed in the very first line, **before** the metadata. (`dofile` is deprecated as of 0.80)


The full list of metadata tag:

``` lua
-- title:  game title                     -- The name of the cart.
-- author: game developer                 -- The name of the developer.
-- desc:   short description              -- Optional description of the game.
-- script: lua (or moon/wren/js/fennel)   -- Identifies the scripting language used; Lua is the default and most commonly used for TC-80 development.
-- input:  gamepad (or mouse or keyboard) -- Selects gamepad, mouse or keyboard input source. All input types are enabled by default.
-- saveid: MyAwesomeGame                  -- Allows save data to be shared within multiple games on a copy of TIC.
```

#### `title` and `author` tags

The `title` and `author` tags (as well as a cover image) are **required** for uploading to the official website.

#### `desc` tags

Should include a short description of your game.

#### `script` tag

You can use any of the other scripting languages that TIC-80 supports by adding one the following to the metadata:

* For [Moonscript](https://github.com/leafo/moonscript) support `-- script: moon` tag
* For [Javascript (ES5)](javascript) support `// script: js` tag
* For [Fennel](https://fennel-lang.org) support `;; script: fennel` tag
* For [Wren](http://wren.io/) support `// script: wren` tag
* For [Squirrel](http://squirrel-lang.org/) support `// script: squirrel` tag
* For [Janet](https://janet-lang.org/index.html) support `# script: janet` tag

#### `input` tag

To enable [mouse input](mouse-input) only (and disable gamepad/keyboard input) add the `-- input: mouse` tag.

#### `saveid` tag

It's highly recommended if using [pmem](pmem) to use a unique `saveid`.  This will allow your cartridge's
persistent memory to persist even if you are still continuing to edit the code.  Otherwise a `saveid`
will be generated for you based on a MD5 hash of your code.


### The TIC-80 API

Please see [API Reference](API) for a full list of built-in functions or to download
a quick function reference cheat sheet.

### Using an External Editor

Remember, it's also easy to use an [external editor](external-editor) to write your code.

### Emacs Mode

The code editor has an "Emacs Mode" which can be turned on from the Code Editor option sub-menu. [Emacs](https://www.gnu.org/software/emacs/) is a very powerful code editor, which boast good productivity through a large set of keyboard bindings (among other things). The emacs mode thus brings in some of the most commonly used key bindings from emacs to the TIC-80 code editor. Here is a list of the bindings that are supported:
| Key Binding | Functionality |
|-------------|---------------|
| ctl-a       | Begining of line |
| ctl-e       | End of line |
| ctl-n       | Next line |
| ctl-p       | Previous line |
| ctl-f       | Forward char |
| ctl-b       | Backward char |
| alt-f       | Forward word |
| alt-b       | Backward word |
| ctl-d       | Delete char |
| alt-d       | Delete word |
| ctl-k       | Delete line |
| alt-k       | Duplicate line |
| ctl-j       | Newline |
| ctl-w       | Cut Selection |
| alt-w       | Copy Selection |
| ctl-y       | Paste |
| ctl-/       | Undo |
| alt-/       | Redo (unconventional) |
| alt-;       | Comment line |
| ctl-space   | Toggle mark (keyboard driven selection) |
| alt-n       | Page down |
| alt-v       | Page up |
| ctl-l       | Cycle center line (center, top, bottom) |
| alt-g       | Goto line |
| alt-s       | Search code |

### Structured Edition
Structured edition is an edition mode, available only for lisp-like languages like Scheme, Janet and Fennel. It helps the user to keep the program well written by automatically balancing the parenthesis and editing code at an [S-Expression](https://en.wikipedia.org/wiki/S-expression) level. It will be harder to delete parenthesis until the expression is emptied first, to help keep the balance. Here are some key bindings available in structured edition languages:

| Key Binding | Functionality | 
|-------------|---------------|
| ctl-down or alt-S | S-Expify (add parenthesis around word or s-expression) |
| ctl-up | Extirp from S-Expression (remove word or s-expression from enclosing s-expression)