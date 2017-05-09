## Windows
The folder structure should be
```
.
|-- Dosbox
|   |-- DOSBox.exe
|   |-- SDL.exe
|   |-- SDL_net.exe
|   |-- dosbox-0.74.conf
|-- Masm
|   |-- BSCMAKE.EXE
|   |-- BSCMAKEV.EXE
|   |-- ...More files
|-- Projects
|   |-- helo.asm
|-- Dos.bat
|-- Dos.cpp
|-- Dos.exe
|-- ml.bat

```
## Mac
To convert the script into an application, use [Platypus](https://sveinbjorn.org/platypus)
```
.
|-- AutoDOSBox.app
|   ├── Contents
|       ├── Resources
|           ├── DOSBox.app
|           ├── AppSettings.plist
|           ├── appIcon.icns
|           ├── MainMenu.nib
|           ├── script
|       |-- MacOS
|           ├── AutoDOSBox
|       |-- info.plist
|-- Masm
|   |-- BSCMAKE.EXE
|   |-- BSCMAKEV.EXE
|   |-- ...More files
|-- Projects
|   |-- helo.asm
|-- ml.bat
|-- AutoDOSBox.sh
```