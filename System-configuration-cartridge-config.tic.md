# Console commands
```
`config`         Open config.tic file in the code editor.
`config reset`   Reset config.tic to the default values.
```
 
![video15](https://github.com/nesbox/TIC-80/assets/26139286/2334cad9-dffe-4d58-a4d8-494fed840e20)

# Parameters
## Color parameters
```lua
BG     =15, --background
FG     =12, --foreground ie text
STRING =4,
NUMBER =11,
KEYWORD=3,  --function, if, true... 
API    =5,  --TIC, print, cls...
COMMENT=14,
SIGN   =13, --*, -, =, (...
SELECT =14,
CURSOR =2,
```

## Font parameters
```lua
SHADOW =true,
ALT_FONT=false,
```
`ALT_FONT=true` sets the small font in the code editor as default.

## Delimiters parameters
```lua
MATCH_DELIMITERS=true,
AUTO_DELIMITERS=false,
```
`MATCH_DELIMITERS` allows to highlight delimiters matching the one under the cursor.  
`AUTO_DELIMITERS` allows to autocomplete delimiters. When a `(` is written, the corresponding `)` is added, etc.

## Others
```lua
UI_SCALE=4
```
Sets the size of the TIC80 window.

```lua
SOFTWARE_RENDERING=false
```
Switch from SDLGPU to SDL2 rendering which may be more stable but does not allow to use CRT effect. Linked to issue [#1566](https://github.com/nesbox/TIC-80/issues/1566).
