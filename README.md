# MapleStory Controller updates

No GitHub account is needed to download or install updates.

## Windows

Download [Enable-Internet-Updates.zip](https://github.com/xiengsaephan1/maplestory-controller-updates/releases/latest/download/Enable-Internet-Updates.zip), close the controller, extract the whole ZIP, then run **Install.cmd**. Select your controller folder if prompted.

## Ubuntu

Download [Enable-Internet-Updates-Ubuntu.zip](https://github.com/xiengsaephan1/maplestory-controller-updates/releases/latest/download/Enable-Internet-Updates-Ubuntu.zip), close the controller, and extract the whole ZIP. Open a terminal in that folder and run `bash Install-Ubuntu.sh`.

Enter the existing controller folder, or accept `~/MapleStoryShared` for a new installation. The installer adds **MapleStory Controller** to the application menu. Python 3.10+ and Tkinter are required. If Tkinter is missing, install it with `sudo apt install python3-tk`. Your existing Wine/game-input setup is still required for live control.

## After installing once

Start the controller normally. New versions are offered at startup with an Update/Later choice. Updates preserve personal profiles, key bindings, selected hunting areas, recordings and learned movement. Offline update checks do not prevent launching the installed controller.

See [the latest release](https://github.com/xiengsaephan1/maplestory-controller-updates/releases/latest) for current packages. Public packages contain inspectable runtime code; the development source repository is private.
