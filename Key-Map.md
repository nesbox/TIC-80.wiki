TIC supports input from up to 4 players. The keymap can be changed in the **Game Menu**, which can be accessed by issuing the `menu` command in the console or pressing ESC during play in an exported cart. From the Game Menu, select **OPTIONS**, then **SETUP GAMEPAD**, and choose the tab for the player you want to configure. Use **SAVE MAPPING** there to keep the layout after closing TIC-80.

[btn](btn)(id) returns true if button is pressed in the current frame.
[btnp](btnp)(id) returns true if pressed in the current frame but wasn't pressed in the previous one.
[btnr](btnr)(id) returns true if released in the current frame.

Here's a table that summarizes the ID's to interrogate:

|Action |P1 ID |P2 ID |P3 ID |P4 ID |
|:-----:|:----:|:----:|:----:|:----:|
|Up     |0     |8     |16    |24    |
|Down   |1     |9     |17    |25    |
|Left   |2     |10    |18    |26    |
|Right  |3     |11    |19    |27    |
|A      |4     |12    |20    |28    |
|B      |5     |13    |21    |29    |
|X      |6     |14    |22    |30    |
|Y      |7     |15    |23    |31    |

**Note: Specifying any button index below 0 or above 31 will wrap around the value consecutively.**

The default keymapping for Player 1 is:

|Action |Key (QWERTY)|
|:-----:|:----------:|
|Up     |Up Arrow    |
|Down   |Down Arrow  |
|Left   |Left Arrow  |
|Right  |Right Arrow |
|A      |Z           |
|B      |X           |
|X      |A           |
|Y      |S           |

On Android, the on-screen gamepad and keyboard follow the cart's `input` [metadata](Cartridge-Metadata#the-input-tag) tag. The on-screen pad feeds player 1; the sokol Android builds also read physical gamepads and can fill all four slots, and a hardware keyboard still goes through the same key bindings as on desktop.
