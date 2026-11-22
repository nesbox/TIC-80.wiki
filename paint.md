`paint(x, y, color, bordercolor=-1)`

## Parameters
* **x, y** : [coordinates](coordinate) of the pixel where the fill starts
* **color** : the index of the color in the [palette](palette) that will be used to fill the area; see [fill patterns](fill-patterns)
* **bordercolor** : an optional color index the fill stops at. `-1` (default) fills the whole contiguous area of the starting pixel's color

## Description

This function fills a contiguous area with a new color — the paint-bucket tool of the code layer. Without `bordercolor`, every pixel connected to `(x, y)` that has the same color as `(x, y)` is replaced. With `bordercolor`, the fill spreads until it reaches a pixel of that color, which lets you fill an area enclosed by an outline.

Calling `paint` on a screen coordinate outside 0..239 / 0..135 does nothing.

## Example

```lua
function TIC()
    cls(0)

    -- an outlined area
    circb(60, 68, 40, 12)
    circb(60, 68, 30, 12)

    -- fill the ring between the two circles with color 4
    paint(60, 68 + 35, 4, 12)

    -- a plain flood fill
    rectb(140, 30, 60, 60, 11)
    paint(170, 60, 9)
end
```
