- `btnr(id) -> is_released`
- `btnr() -> GAMEPADS data`

## Parameters
* **id** : id (0..31) of the button we want to interrogate (see the [key map](Key-Map) for reference or type `help buttons` in console).

## Returns
* **is_released** : button was released since the last frame (true/false)
* **GAMEPADS data** : 32-bit value that represents the buttons released since the last frame

## Description
This function returns `true` only if the button with the supplied **id** was pressed in the previous frame and is not pressed now. Use [btnp](btnp) for the opposite edge (newly pressed) and [btn](btn) for the held state.

## Example

```lua
-- count the shots released during a frame
shots = 0

function TIC()
    cls(0)

    if btnr(4) then
        shots = shots + 1
    end

    print("released: " .. shots, 10, 10, 12)
end
```
