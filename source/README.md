# Mod Kit source code

The multiplayer mod and the server are in [their own repository](https://github.com/csdave420/Lay-OF-Land-SERVER).

The code of Mod Kit version 1.1.1.

| Folder or file | What it does |
| --- | --- |
| `app` | The program, in Go. It serves the window on this PC only and does everything with files. |
| `app/data` | The built-in lists: names, ID numbers and values of the game's items, recipes, creatures and so on, and the names of its classes and functions. |
| `ui` | The window, in JavaScript. |
| `lua/lotl.lua` | The commands mods can use. Every mod gets its own copy. |
| `lua/helper` | The small mod that connects the Mod Kit to the running game. |
| `lua/templates` | The examples under "New mod". |

## Build it
You need Go 1.27 and Node.js. Run this command in this folder, on Linux, macOS or in Git Bash on Windows:

```
sh build.sh
```

The result is identical to the `LOTLModKit.exe` in `builds/1.1.1`.

The lists in `app/data` are facts about the game version built on 22 December 2026. There are no files, pictures, sounds or code from the game in here.
