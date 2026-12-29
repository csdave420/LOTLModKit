# Patch notes

Newest version first. All builds are kept in the [builds](builds) folder. The multiplayer mod and the server are in [their own repository](https://github.com/csdave420/Lay-OF-Land-SERVER).

## Mod Kit 1.1.1 (28 December 2026)

Test build. **Giving items works in the real game now.** Everyone who makes mods should update.

**Works with:** the same as 1.1. The helper is new, so update it too.

### Fixed
- **Giving yourself items** under "Live game", and `lotl.give` in scripts. The item number got lost on the way, so the item never arrived.
- **A nearly full bag:** `lotl.give` gave nothing if only part of the amount fitted. Now you get as many as fit.

### New
- `lotl.give(item, count, player, true)` gives items without a message on the screen.
- `lotl.spell(table)` prepares a table for the game's own functions, with every name written the way the game writes it.

### Good to know
- **What was wrong:** the game writes the name `ItemID` as `ItemId`. UE4SS only finds names with exactly the same capitals and gives no error.
- **How sure this is:** the [Menu Crafting](https://github.com/csdave420/LOTLMenuCrafting) mod uses the same commands, and items made with it arrive in the real game. The Mod Kit itself was tested with a stand-in for the game that now treats names the same way.
- **Updating:** replace `LOTLModKit.exe`, click "Update" at **Helper** in **Set up**, and restart the game. Then click "Update commands" at your own script mods in **My mods**.
- **Mods you already shared** keep the old commands. If one gives items, update it and share it again.

### Files
| File | SHA-256 |
| --- | --- |
| [LOTLModKit-1.1.1.zip](builds/1.1.1/LOTLModKit-1.1.1.zip) | `eed752d7f591f7f4328f9b2d082c69647506a6a1082f60b6ba4e2b0a43706361` |
| LOTLModKit.exe (inside the zip) | `11073c5ded91a687153d29060c36c28ac213e81c3bbe38cd4e51c87cfc6ae628` |

## Mod Kit 1.1 (25 December 2026)

Test build. **You can now see which version of a mod you have.**

**Works with:** the same as 1.0. The helper hasn't changed, so you don't need to install it again.

### New
- **My mods** shows the version of every mod, also of mods that weren't made with the Mod Kit, such as the multiplayer mod.
- **The page of your own mod** shows its version next to the name.
- **"Install a zip"** shows which version is in the zip and which one you have now.
- **The Mod Kit** shows its own version at the top left.

### Changed
- "Its page on GitHub" opens the Mod Kit's own repository.

### Good to know
- The version is read from the mod's own script. A mod that doesn't say its version shows none.
- **Updating:** close the Mod Kit and replace `LOTLModKit.exe` with the new one. Your mods stay as they are.

### Files
| File | SHA-256 |
| --- | --- |
| [LOTLModKit-1.1.zip](builds/1.1/LOTLModKit-1.1.zip) | `4351c0148f54bc5baa2ba1bbe8b4f836a1650ac143f0fe637ebbd6b14dcc1e11` |
| LOTLModKit.exe (inside the zip) | `4978c4f6d881a0a6c8c1c72377ef753de6bf775d634faa4f1a5e3c8cb12826a9` |

## Mod Kit 1.0 (24 December 2026)

Test build. **The first version.**

**Works with:** UE4SS v4.0.0, Windows 10 and 11, and the game version built on 22 December 2026. With another version of the game, it reads the item list from your own game.

### New
- **Mods without code:** change 455 items, 323 recipes, 44 creatures, 83 loot lists and 14 spells, plus the player and how many animals and monsters appear.
- **Live changes** reach a running game within a second or two. Turning a mod off puts the game's own values back. The game's files are never changed.
- **"Change many"** sets or multiplies one value for everything in a list.
- **Script editor** with six examples, a list of commands, a check for mistakes, and "Save and reload" into the running game.
- **Game data:** all items, creatures and so on with their values, and 163 classes with 628 functions.
- **Live game:** give yourself items, make creatures appear, change the time, and run scripts while you play.
- **Sharing:** turn mods on and off, install them from a zip, and share your own as a zip that works without the Mod Kit.
- **Set up** installs UE4SS, the crash fix and the helper mod, and can switch all mods off for a while.

### Good to know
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
