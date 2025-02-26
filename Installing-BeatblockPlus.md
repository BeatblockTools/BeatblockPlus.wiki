# Installation
This page will help you get started with Beatblock modding. You can use mods on itch.io or the Steam version of the game.
There are only 2 steps, installing lovely-injector and installing BeatblockPlus.

## Installing lovely-injector
**1)** Download [lovely-injector](<https://github.com/ethangreen-dev/lovely-injector/releases/latest>), we will use this to inject our mods into the game. You probably used this if you modded Balatro before.\
**2)** In Steam, right-click Beatblock and click "Properties -> Installed Files -> Browse" to open the game's installation folder. If you are using the itch.io version open the game's installation folder.\
**3)** Copy the `version.dll` file inside lovely-injector to your game directory.\
**4)** Open the game, if a terminal opens with the game that means you've successfully downloaded the injector.\
\
![image](https://github.com/user-attachments/assets/69076cf8-0d08-4963-a608-8bd0ed7563fb)

## Installing BeatblockPlus
Next, we will install BeatblockPlus.\
BeatblockPlus provides utilities for mod developers and an in-game mod menu for users, so it's essential.\

**1)** Download [BeatblockPlus](https://github.com/BeatblockTools/BeatblockPlus/releases/latest)\
**2)** Unzip the downloaded zip file inside the `%AppData%/Beatblock/Mods` folder.\
**3)** Open the game, if you see a "mods" button in the main menu, that means you've successfully downloaded BeatblockPlus.\
\
![image](https://github.com/user-attachments/assets/ef7bb4f7-ba11-4dfe-ba56-7a7607c7da1e)


You are now ready to download and use mods!

# Uninstalling
If you don't want to use mods anymore you can simply delete the `version.dll` file and the contents of the `%Appdata%/beatblock/Mods` folder.\
If you want to disable a certain mod temporarily you can create a folder named `disabled` inside your Mods folder and put the mod inside.\
Lastly, if you want to disable all mods temporarily you can launch the game with the `--disable-mods` startup argument.