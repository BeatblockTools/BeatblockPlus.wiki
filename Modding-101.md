This guide will teach you how to register a mod that appears in the mod menu (but does nothing).

# Creating the Mod
Open your `%AppData%\beatblock\Mods\` folder and create a new folder inside for your mod.

Inside the mod folder create a file named `mod.json`. This file will hold data about your mod such as the name, description, author and version.\
This step is required if you want to upload your mods to the modding discord server.\
You can copy the template below:
```json
{
    "id": "my-awesome-mod",
    "name": "My Awesome Mod",
    "author": "My Name",
    "description": "Hello!!! This is my mod :D",
    "version": "1.0.0",
    "enabled": true
}
```
The id must match the mod folder's name.

## [OPTIONAL] Adding a Mod Icon
If you want to add an icon to your mod simply add an image named `icon.png` inside your mod folder.
The image must be 73x33 and has no color limitations.


Your mod folder should look like this:\
![image](https://github.com/user-attachments/assets/0bbb71fd-2faf-4428-819e-84732834e7b8)

After that open your game and verify that your mod is loaded:\
![image](https://github.com/user-attachments/assets/4697ebf0-e5b9-481a-842d-00f6e1149875)

