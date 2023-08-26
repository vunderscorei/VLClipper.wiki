# Compiling VLClipper

VLClipper is written in python, and compilation is done through pyinstaller, so the only real requirements are python3 and pip. While it's recommended you use a virtual environment, its not necessary for compilation.

## Windows
`cd` into the project directory and run `winmake.bat`. Inside the `dist` directory will be a directory named `VLClipper`. Copy this somewhere, and run `VLClipper.exe` inside. Currently no setup program is generated, so you'll need to make your own Start Menu shortcuts.

## macOS
Due to the mess of how macOS handles its python installations, its **strongly** recommended to use a virtual environment. `cd` into the project directory and run `make`. Inside the `dist` directory will be `VLClipper.app`. With no signing certificate, macOS may complain about the application being from an unidentified developer. If so, right click on it, and select "Open". This will permanently suppress the issue.

## Linux
Currently, **no testing** has been performed on Linux. In theory the following works, but it may not.
`cd` into the project directory and run `make`. Inside the `dist` directory will be an executable named `VLClipper`

## Manual Compilation
If you'd rather compile VLClipper the old fashioned way (or the makefiles are broken), it's only slightly more complicated. First, `cd` into the project directory and delete the `build` and `dist` folders, if they exist. Next, run `defaults_generator.py` to generate the default config files. Finally, run `pyinstaller --noconfirm pyinstaller.spec` to build the application. A compiled executable for your OS will be placed in the `dist` folder.