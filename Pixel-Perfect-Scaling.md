# Pixel-perfect scaling

TIC-80 draws a 240×136 screen. The window is sized by an integer scale so that every TIC-80 pixel covers the same number of screen pixels and the picture keeps its proportions.

**INTEGER SCALE** in the game menu and in the [menu bar](Menu-Bar) OPTIONS keeps the window at whole multiples of 240×136. Turn it off on small screens (phones, small handhelds) to fill the available space with a fractional scale — the picture is no longer pixel-perfect, but it uses the whole display.

`--scale=<int>` sets the startup window scale; the maximum is chosen to fit your screen.

<img width="375" height="666" alt="7186cd3d58a1ca04b66dc933644c3c67-removebg-preview" src="https://github.com/user-attachments/assets/241eb27f-9ffa-44cd-a40a-a229038a42fe" />
