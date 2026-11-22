- `keyr(code) -> is_released`
- `keyr() -> is_any_released`

## Parameters
* **code** : the key code to check (1..94), see the [key map](key#parameters) or type `help keys` in console.

## Returns
* **is_released** : the key was pressed in the previous frame and is not pressed now (true/false)
* **is_any_released** : true if any key was released since the previous frame

## Description
This function returns `true` only for the frame in which the given key goes up. Use [keyp](keyp) for the opposite edge (newly pressed) and [key](key) for the held state.

## Example

```lua
-- count the keys released during a frame
releases = 0

function TIC()
    cls(0)

    if keyr(1) then -- the A key
        releases = releases + 1
    end

    print("released: " .. releases, 10, 10, 12)
end
```
