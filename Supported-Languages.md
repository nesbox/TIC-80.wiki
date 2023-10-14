TIC-80 Supports multiple scripting languages, including:

* [Fennel](https://fennel-lang.org)
* [Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) (ES2020 as of 1.1)
* [Lua](https://www.lua.org) ([lua 5.3](https://github.com/lua/lua/tree/75ea9ccbea7c4886f30da147fb67b693b2624c26))
* [Moonscript](https://moonscript.org)
* [Ruby](https://www.ruby-lang.org/en/) ([mRuby](https://mruby.org/docs/api/) 3.0)
* [Squirrel](http://www.squirrel-lang.org)
* [Wren](http://wren.io/)
* [Janet](https://janet-lang.org/)
* [Scheme](https://www.scheme.org/) ([s7](https://ccrma.stanford.edu/software/s7/s7.html))
* [Python](https://www.python.org/) ([pocketpy](https://github.com/blueloveTH/pocketpy))


TIC-80 also supports compiled languages via
our [WASM support](wasm).  If your compiled language of choice can compile to Web Assembly there is a good chance you could use it to develop for TIC-80.

You need to specify the language you use by adding one the following to the [metadata](https://github.com/nesbox/TIC-80/wiki/Cartridge-Metadata):

| Language       | Tag                   |
|----------------|-----------------------|
| For Fennel     | `;; script: fennel`   |
| For Javascript | `// script: js`       |
| For Lua        | `-- script: lua`      |
| For Moonscript | `-- script: moon`     |
| For Ruby       | `# script:  ruby`     |
| For Squirrel   | `// script: squirrel` |
| For Wren       | `// script: wren`     |
| For Janet      | `# script: janet`     |
| For Scheme     | `;; script:  scheme`  |
| For Python     | `# script: python`    |

Note: If no script tag is added it will be considered as a Lua cart.

## Starting New Compiled from Source Project

- See [WASM Support](wasm).

## Starting New Scripting Project
To see a demo or start a new project in your scripting language of choice just start up TIC-80 and from the console type `new [lang]`, for example for a Wren project just type:

```
new wren
```
Type `help new` to print arguments for each language.

for some on-screen guidance.

## Python Integration
Python integration is based on [pocketpy](https://github.com/blueloveTH/pocketpy), the list of available modules can be found in the [documentation](https://pocketpy.dev/).

## Structured Edition
Structured edition is an edition mode, available only for lisp-like languages like Scheme, Janet and Fennel and with the [Emacs mode](https://github.com/nesbox/TIC-80/wiki/Hotkeys#emacs-mode) enabled. It helps the user to keep the program well written by automatically balancing the parenthesis and editing code at an [S-Expression](https://en.wikipedia.org/wiki/S-expression) level. It will be harder to delete parenthesis until the expression is emptied first, to help keep the balance. Here are some key bindings available in structured edition languages:

| Key Binding       | Functionality                                                                      | 
|-------------------|------------------------------------------------------------------------------------|
| ctl-down or alt-S | S-Expify (add parenthesis around word or s-expression)                             |
| ctl-up            | Extirp from S-Expression (remove word or s-expression from enclosing s-expression) |

## Fennel `strict` Tag
See [metadata page](https://github.com/nesbox/TIC-80/wiki/Cartridge-Metadata).  
[TODO](https://github.com/nesbox/TIC-80/pull/1653)

## Using Typescript
Scrambier developped a tool to use typescript in TIC-80 that you can find on the [external tools](https://github.com/nesbox/TIC-80/wiki/tools#bundling) page.