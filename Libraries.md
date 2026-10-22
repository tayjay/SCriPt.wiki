# Libraries (`require` & the `lib/` folder)

As your scripts grow you'll want to share helper functions and data between them instead of copy-pasting. SCriPt supports Lua's standard `require` for exactly this, scoped to a dedicated library folder.

## The `lib/` folder

Shared library modules live in:

```
LabAPI/SCriPt/Scripts/lib/
```

Files in `lib/` are **not** run as scripts on their own (unlike files in `global/` or a `<port>/` folder). They only load when another script `require`s them.

## Writing a library module

A library module is a normal Lua file that **returns a value** (usually a table of functions). This is the **same shape as a script** — a script is just a module SCriPt loads automatically (and whose optional `load()`/`unload()` it calls), but a required library's `load()`/`unload()` functions are not called automatically. For example, create `Scripts/lib/util.lua`:

```lua
local util = {}

function util.greet(player)
    player.SendBroadcast("Welcome, " .. player.DisplayName .. "!", 5)
end

function util.count_scps()
    return #Players.ByTeam(Team.SCPs)
end

return util
```

## Using it from a script

In any script in `global/` or `<port>/`, call `require` with the module name (no `.lua`, no path):

```lua
local util = require("util")   -- loads Scripts/lib/util.lua

local greeter = {}

function greeter.load()
    Events.Player.Joined.add(greeter.onJoined)
end

function greeter.onJoined(args)
    util.greet(args.Player)
end

return greeter
```

## Name resolution

`require("name")` looks for, in order:

| `require(...)` | Resolves to |
|----------------|-------------|
| `require("util")` | `lib/util.lua` |
| `require("util")` | `lib/util/init.lua` |
| `require("combat.aim")` | `lib/combat/aim.lua` (a `.` becomes a folder separator) |

The result is **cached within each script** — requiring the same module again in that script returns the same value without re-running the file. Each script has its own Lua state, so separate scripts get separate copies of the module.

## Sandbox notes

- `require` is available to scripts even while sandboxed.
- For safety, resolution is locked to the `lib/` folder — you cannot `require` a path outside it (no `..` traversal, no absolute paths).
- The broader loaders (`dofile`, `loadfile`, `load`) are **disabled** while sandboxed; only `require` is available. They are re-enabled with the `full_access` config option, but file loaders still stay within the `Scripts` folder (see [Dangerous](https://github.com/tayjay/SCriPt/wiki/Dangerous)).
