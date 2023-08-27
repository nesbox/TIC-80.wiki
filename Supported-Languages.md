TIC-80 Supports multiple scripting languages, including:

* [Fennel](https://fennel-lang.org)
* [Javascript (ES5)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [Lua](https://www.lua.org)
* [Moonscript](https://moonscript.org)
* [Ruby](https://www.ruby-lang.org/en/) (Ruby 2.x compatible [mRuby](https://mruby.org/docs/api/), specifically)
* [Squirrel](http://www.squirrel-lang.org)
* [Wren](http://wren.io/)
* [Janet](https://janet-lang.org/)
* [Scheme](https://www.scheme.org/) ([s7](https://ccrma.stanford.edu/software/s7/s7.html))
* [Python](https://www.python.org/)


TIC-80 also supports compiled languages via
our [WASM support](wasm).  If your compiled language of choice can compile to Web Assembly there is a good chance you could use it to develop for TIC-80.

### Starting a new compiled from source project

- See [WASM Support](wasm).

### Starting new scripting project

You can use any of the other scripting languages that TIC-80 supports by adding one the following to the metadata:

* For [Moonscript](https://github.com/leafo/moonscript) support `-- script: moon` tag
* For [Javascript (ES5)](javascript) support `// script: js` tag
* For [Fennel](https://fennel-lang.org) support `;; script: fennel` tag
* For [Wren](http://wren.io/) support `// script: wren` tag
* For [Squirrel](http://squirrel-lang.org/) support `// script: squirrel` tag
* For [Janet](https://janet-lang.org/index.html) support `# script: janet` tag


To see a demo or start a new project in your scripting language of choice just start up TIC-80 and from the console type `new [lang]`, for example for a Wren project just type:

```
new wren
```

or

```
help new
```

for some on-screen guidance.

