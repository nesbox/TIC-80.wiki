`rrectb(x, y, width, height, color, radius=-1, exponent=2)`

## Parameters
* **x, y** : [coordinates](coordinate) of the top left corner of the rectangle
* **width** : the width of the rectangle in pixels
* **height** : the height of the rectangle in pixels
* **color** : the index of the color in the [palette](palette) used for the border; see [fill patterns](fill-patterns)
* **radius** : corner radius in pixels. `-1` (default) uses half of the shorter side, giving a capsule; `0` draws a plain [rectb](rectb)
* **exponent** : shape of the corners. `2` (default) is a circle; values below `2` make the corners more pointed, values above `2` make them squarer. Clamped to `0.3...8`

## Description

This function draws a one pixel thick rounded rectangle border at the specified position.

See also:

- [rrect](rrect) - fill the rounded rectangle

## Example

```lua
function TIC()
    cls(0)

    rrectb(10, 10, 60, 24, 12)
    rrectb(80, 10, 60, 40, 11, 10, 2)
    rrectb(150, 10, 60, 40, 9, 10, 4)
end
```
