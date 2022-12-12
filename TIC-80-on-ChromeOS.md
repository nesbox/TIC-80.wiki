Crostini is a Linux container with a minimal Debian setup as the operating system.

Follow these steps to install TIC-80 on your ChromeOS-based system via Crostini.

# Requirements

* A recent Chromebook/Chromebox/Chromebit/etc. (2020 or later)
* If ChromeOS is managed, you might not be able to enable Crostini

# Install

Open the Settings application. Select "Advanced", then "Developers".

Click "Turn on" to enable Linux via Crostini. Follow the steps on the screen.

When you get a terminal window, exit it.

[Download TIC-80](https://github.com/nesbox/TIC-80/releases/download/latest/tic80-v1.0-linux.deb). Open the file you downloaded and click "Install".

TIC-80 will be located in the **Linux apps** folder. Open it (it's indicated by a penguin icon because
Crostini does not know TIC-80's icon) and start creating games in a tiny computer.

I recommend enabling **GPU rendering support for Crostini**, **Crostini IMEs**, and if you use the tablet mode, **OSK for Crostini**. All of these hidden support addons can be found in `chrome://flags`. Their names are:

* Crostini GPU Support (`crostini-gpu-support`)
* Crostini IME Support (`crostini-ime-support`)
* Crostini Virtual Keyboard Support (`crostini-virtual-keyboard-support`)

# Known issues

Please edit this page if you run into an issue ;)

## Rendering

### Fullscreen breaks ChromeOS rendering

Enabling full screen causes a problem with rendering ChromeOS. To fix this:
1. Press **Search**/**Launcher** and type "terminal", then press **Enter**
2. Right-click the Terminal icon on the shelf, and click "Shut down Linux"
3. Click "penguin" to start Linux.
4. Wait until you get a shell prompt, then run the following command:
   
   ```bash
   rm -r $HOME/.local/share/com.nesbox.tic
   ```
   
   **Warning:** This resets TIC-80 to default preferences. You should back up this folder,
   ideally with:
    
   ```bash
   cp -r $HOME/.local/share/com.nesbox.tic $HOME/ticbackup_$RANDOM
   ```
   
   The command above will back up the current TIC-80 configuration to your Linux home directory.
5. Close the terminal and run TIC-80 again.