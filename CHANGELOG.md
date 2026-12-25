# Patch notes

Newest version first. All versions are kept in the [builds](builds) folder.

## 1.0 (24 December 2026)

First version. Test build.

**Works with:** UE4SS v4.0.0, Windows 10 and 11, and the game version built on 22 December 2026. With another version of the game, it reads the item list from your own game.

### New
- Make mods without code: change 455 items, 323 recipes, 44 creatures, 83 loot lists and 14 spells, plus the player and how many animals and monsters appear.
- Changes reach a running game within a second or two. Turning a mod off puts the game's own values back. The game's files are never changed.
- "Change many" sets or multiplies one value for everything in a list.
- Script editor with six examples, a list of commands, a check for mistakes, and "Save and reload" into the running game.
- Game data: all items, creatures and so on with their values, and 163 classes with 628 functions.
- Live game: give yourself items, make creatures appear, change the time, and run scripts while you play.
- Turn mods on and off, install them from a zip, share your own as a zip that works without the Mod Kit.
- Sets up UE4SS, the crash fix and the helper mod, and can switch all mods off for a while.

### Known limits
- Tested only with a stand-in for the game so far, not in the real game.
- A new mod loads when the game starts. After that, changes to it apply while you play.
- Names, pictures, sounds and models can't be changed yet.
- When you play together, everyone needs the same mods. Creatures you make appear are not shared with other players.
- The program is not signed, so Windows may show a warning.

### Files
| File | SHA-256 |
| --- | --- |
| [LOTLModKit-1.0.zip](builds/1.0/LOTLModKit-1.0.zip) | `65993eeb26b0003c17a1ed50d61ce322b0d97334674b0c10392a7c80c10dc867` |
| LOTLModKit.exe (inside the zip) | `f3450647602d960afdcc9195bf80ce9d5a01435829fd8ba8d196f14983f4c551` |

The [source code](source) builds the same `LOTLModKit.exe`.
