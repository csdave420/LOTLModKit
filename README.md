# LOTL Mod Kit

A Windows program for making, testing and sharing mods for the game [Lay of the Land](https://store.steampowered.com/app/2776090). You don't need to know how to code to start. This is an unofficial fan tool, not made or supported by the game's developer.

**[Download LOTLModKit-1.1.zip](https://github.com/csdave420/LOTLModKit/raw/main/builds/1.1/LOTLModKit-1.1.zip)** · [Patch notes](CHANGELOG.md) · [Source code](source)

**This is a test build.** It was tested with a stand-in for the game, not in the real game yet. Back up your saves before you use it: copy the folder `%LOCALAPPDATA%\LayOfTheLand\Saved\SaveGames`.

![Changing the damage and speed of the Copper Sword](images/change-values.png)

## What it does
- **Change the game without code:** items, recipes, creatures, loot, spells, the player, and how many animals and monsters appear. A running game follows within a second or two. Turning a mod off puts the game's own values back.
- **Write scripts:** six Lua examples to start from, and simple commands such as `lotl.give("Rope", 5)`. "Save and reload" loads your change into the running game.
- **Look things up:** every item and creature with its values, and the names of the game's classes and functions.
- **Test live:** give yourself items, make creatures appear, change the time of day.
- **Share:** pack a mod as a zip, install other people's zips, turn mods on and off, and see which version you have. Others don't need the Mod Kit to play your mod.

It can't change names, pictures, sounds or models yet. The game's own files are never changed.

![The script editor with its list of commands](images/script-editor.png)

## Get started
You need Windows 10 or 11 and your own copy of the game.

1. Extract the zip and run `LOTLModKit.exe`. Windows may warn that the program is not signed. Choose "More info", then "Run anyway".
2. Open **Set up** and work down the list: the mod loader ([UE4SS v4.0.0](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0)), the crash fix and the helper.
3. Go to **My mods**, click **New mod** and keep **Change values** selected.
4. Start the game, load a world and change something, such as a sword's damage.

`README.txt` in the zip has the rest, including how to remove it.

## Good to know
- When you play together, everyone needs the same mods.
- Only install mods from people you trust. A mod can do whatever a program on your PC can do.
- The built-in lists are from the game version of 22 December 2026. With another version, the Mod Kit can read the list from your own game.

To play with others, see the [multiplayer mod and dedicated server](https://github.com/csdave420/Lay-OF-Land-SERVER).
