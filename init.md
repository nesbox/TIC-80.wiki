# init

TIC-80 calls the [BOOT](BOOT) callback once when the cartridge is first started, before the first `TIC()` frame. Put your one-time setup there:

```lua
function BOOT()
    -- init your stuff here
    t = 0
end

-- executed 60 times every second
function TIC()
    cls(12)
    print("HELLO WORLD!",84,64)
    t=t+1
end
```

Code outside the callbacks also runs once when the cart starts, so a plain `t = 0` at the top of the file works too. `BOOT` is the callback the runtime itself calls, and it works the same in every supported language.
