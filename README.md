# LOTL Mod Kit

A Windows program for making, testing and sharing mods for the game Lay of the Land, with or without code. This is an unofficial fan project, not made or supported by the game's developer.

**This is a test build.** It was tested with a stand-in for the game, not in the real game yet. Back up your saves before you use it.

[Patch notes](PATCH_NOTES.md) · [All builds](builds) · [Source code](source)

**Want to play with others?** Get the [multiplayer mod and dedicated server](https://github.com/csdave420/Lay-OF-Land-SERVER).

![Changing the damage and speed of the Copper Sword](images/change-values.png)

## Where to get everything

| What | Who needs it | Where to get it |
| --- | --- | --- |
| Mod Kit 1.1.1 | Everyone who makes mods | [LOTLModKit-1.1.1.zip](https://github.com/csdave420/LOTLModKit/raw/main/builds/1.1.1/LOTLModKit-1.1.1.zip) |
| UE4SS v4.0.0, which loads the mods | Everyone who makes or plays with mods | [UE4SS_v4.0.0.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/v4.0.0/UE4SS_v4.0.0.zip) from its [official release page](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0) |
| The crash fix and the helper | Everyone who makes mods | They are inside the Mod Kit, which installs them for you |
| Lay of the Land | Everyone | Your own copy from [Steam](https://store.steampowered.com/app/2776090) |

### The game's own files
The Mod Kit never changes the game's files, and none of them are in this repository. Turn a mod off and the game's own values come back.

Mod Kit 1.1.1 is made for the game version built on 22 December 2026. With another version, it can read the list of items from your own game.

## What you can do with it
- **Change the game without code:** items, recipes, creatures, loot, spells, the player, and how many animals and monsters appear. A running game follows within a second or two.
- **Write scripts:** six Lua examples to start from, and simple commands such as `lotl.give("Rope", 5)`. "Save and reload" loads your change into the running game.
- **Look things up:** every item and creature with its values, and the names of the game's classes and functions.
- **Test live:** give yourself items, make creatures appear, change the time of day.
- **Share:** pack a mod as a zip, install other people's zips, turn mods on and off, and see which version you have.

It can't change names, pictures, sounds or models yet.

![The script editor with its list of commands](images/script-editor.png)

## Set up the Mod Kit
You need Windows 10 or 11.

1. Back up your saves: copy the folder `%LOCALAPPDATA%\LayOfTheLand\Saved\SaveGames`.
2. Extract `LOTLModKit-1.1.1.zip` and run `LOTLModKit.exe`. If Windows warns about it, click "More info", then "Run anyway".
3. Open **Set up**. The Mod Kit finds the game by itself.
4. At **Mod loader**, click "Install the zip" and choose `UE4SS_v4.0.0.zip`.
5. Click "Install" at **Crash fix** and at **Helper**. Without the crash fix, UE4SS crashes this game at the main menu.
6. Restart the game.

### Update the Mod Kit
1. Close the Mod Kit.
2. Extract the new zip and replace your `LOTLModKit.exe` with the new one.
3. Open **Set up**. If **Helper** shows "Update", click it and restart the game.
4. Open **My mods**. If one of your mods shows "Update commands", click it.

Your mods and what you changed in them stay as they are.

## Make your first mod
1. Go to **My mods**, click **New mod**, keep **Change values** selected and give it a name.
2. Restart the game so that it loads the new mod, and open a world.
3. Pick an item, such as a sword, and type a new number for its damage. "Put back" returns to the game's own value.

After that first restart, your changes show up while you play.

## Share a mod
**Give yours to others:** click **Share** at your mod in **My mods**. You get a zip that also holds the crash fix. Others extract it into the game's folder `steamapps\common\Lay of the Land\LayOfTheLand\Binaries\Win64`. They need UE4SS, but not the Mod Kit.

**Use someone else's:** click **Install a zip** in **My mods** and choose the file. If you already have that mod, your old version is moved to `ue4ss\ModKitBackups`.

Only install mods from people you trust. A mod can do whatever a program on your PC can do. When you play together, everyone needs the same mods.

## If something goes wrong
- **Is it a mod?** Close the game and switch on **Play without mods** in **Set up**. It turns the mod loader off without removing anything.
- **After a game update:** **Set up** says what no longer fits.
- **Remove the Mod Kit:** delete the folder with `LOTLModKit.exe`, the folder `ue4ss\Mods\LOTLModKit` in the game's `Win64` folder, and the folders `%APPDATA%\LOTLModKit` and `%LOCALAPPDATA%\LOTLModKit`.
