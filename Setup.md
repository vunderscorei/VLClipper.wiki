# Setup and Installation

**DOWNLOAD VLCLIPPER [HERE](https://github.com/vunderscorei/VLClipper/releases)**

VLClipper relies on the installation of three programs on your computer in order to operate:
- **[VLC](https://www.videolan.org/vlc/)**: The popular media player, and what's used to playback the DVDs.
- **[HandBrakeCLI](https://handbrake.fr/downloads2.php)**: Video transcoder used to make the files. Note that this command-line version is **not** the same as regular HandBrake.
- **[libdvdcss](https://www.videolan.org/developers/libdvdcss.html)**: Library allowing HandBrakeCLI to open copy-protected DVDs.

VLClipper needs the location of VLC and HandBrakeCLI on your system inputted in the settings pane before you can use it, but each OS handles these slightly differently, so scroll down to the relevant section for your setup.

<img width="494" alt="Settings" src="https://github.com/vunderscorei/VLClipper/assets/101879119/593e27ad-d071-49de-b3d7-0e99a860070c">


## Windows
### VLC
Download and install VLC from [this link](https://www.videolan.org/vlc/download-windows.html). By default, it will install to `C:\Program Files\VideoLAN\VLC\vlc.exe`.

### HandBrakeCLI
Download HandBrakeCLI from [this link](https://handbrake.fr/downloads2.php). You probably want the x64 version. Extract the zip file, and put `HandBrakeCLI.exe` somewhere. If you already have regular HandBrake installed, it's recommended to put HandBrakeCLI in the same directory to make your life simple. By default, this is `C:\Program Files\HandBrake\`, and VLClipper will check `C:\Program Files\HandBrake\HandBrakeCLI.exe` first.

### libdvdcss
If you've already been using regular HandBrake to rip DVDs, you already have this installed. Just make sure `HandBrake.exe` and `HandBrakeCLI.exe` are in the same directory, and you're good to go. Otherwise, download `libdvdcss.dll` from [this link](https://github.com/allienx/libdvdcss-dll/releases/tag/v1.4.3), and place it in the same directory as `HandBrakeCLI.exe` (you may need to unzip it a few times first).

## macOS
The fastest way to get everything installed and configured on macOS is through the use of [brew](https://brew.sh/). If brew is installed, you can install the following to the locations VLClipper checks by default with the following:
- **VLC**: `brew install --cask vlc`
- **HandBrakeCLI**: `brew install handbrake`
- **libdvdcss**: `brew install libdvdcss`

Otherwise, you can install each manually:
### VLC
Download VLC from [this link](https://www.videolan.org/vlc/download-macosx.html), and drag it to the applications folder `/Applications/`. By default, VLClipper will check for `/Applications/VLC.app'.

### HandBrakeCLI
Download HandBrakeCLI from [this link](https://handbrake.fr/downloads2.php), and put it somewhere safe. It's recommended to copy it to `/usr/local/bin/handbrakecli` (and this is where VLClipper will look by default).

### libdvdcss
If you've already been ripping DVDs with regular HandBrake, you already have this installed. Otherwise, download libdvdcss from [this link](https://download.videolan.org/pub/libdvdcss/1.4.2/macosx/), decompress it, and run the installer.

## Linux
VLClipper is **untested** on Linux. As such, the following may or may not work.

Simply install VLC, HandBrakeCLI, and libdvdcss via your package manager of choice. As an example, on Debian: `sudo apt install vlc handbrakecli libdvd-pkg`. By default, VLClipper is looking for VLC at `/usr/bin/vlc` and HandBrakeCLI at `/usr/bin/handbrakecli`. If your system is set up differently, these may have installed somewhere else. You can get their installed paths with `which vlc` and `which handbrakecli` respectively.


