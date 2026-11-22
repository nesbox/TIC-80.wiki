`eval <code>` or `= <code>`

## Parameters
* `<code>` the code you want to run. It should use the same language used by the cart.

## Description
Run code in the console.
Use [trace](https://github.com/nesbox/TIC-80/wiki/trace) to log the results.

You need to run a cart first to launch the virtual machine. Without one the console answers `no cart is running, RUN one first`; an empty input answers `nothing to eval`, and a runtime without eval support answers `'eval' not implemented for the script`.

## Example

```bash
>eval trace("Hello World")
Hello World
>eval t=8

>eval trace("Floor division of 32 by 10 is "..32//10)
Floor division of 32 by 10 is 3
```
