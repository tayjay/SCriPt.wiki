# Example Scripts

A collection of small, complete scripts showing common patterns. Drop these in `SCriPt/Scripts/global` unless noted otherwise.

You can register everything **directly at the top of the file** — SCriPt auto-removes your events, coroutines, commands, settings, and dummies when the script unloads, so no wrapper table or `load()` is required. You may still wrap a script in a returned table with `load()`/`unload()` when you want deferred init or custom teardown (see [Getting Started](https://github.com/tayjay/SCriPt/wiki/Getting-Started)). Several examples below use each style.

> **Convention reminder:** when you *do* use named callbacks on a table, define them with a **dot** (`function mod.fn(args)`), not a colon — a colon adds a hidden `self` and your `args` would arrive as `nil`. An inline `function(args) ... end` doesn't have this pitfall.

## Welcome message (top-level)

The simplest possible script — no wrapper table, no `load()`. Just register the listener at file scope:

```lua
Events.Player.Joined.add(function(ev)
    Server.SendBroadcast("Welcome, " .. ev.Player.DisplayName .. "!", 5)
end)
```

## Re-adding the Skeleton (SCP-3114)

Give Class-D a chance to spawn as SCP-3114 at the start of each round. The short delay lets the initial roles finish spawning first.

```lua
local scp3114 = {}

function scp3114.onRoundStarted()
    local chance = math.random(1, 100)
    if chance <= 25 then
        Timing.CallDelayed(1, function()
            local players = Players.ByRole(RoleTypeId.ClassD)
            if #players > 0 then
                local player = players[math.random(1, #players)]
                player:SetRole(RoleTypeId.Scp3114)
            end
        end)
    end
end

function scp3114.load()
    Events.Server.RoundStarted.add(scp3114.onRoundStarted)
end

return scp3114
```

## A custom command

Creating a `SCriPt.Command` registers it with RemoteAdmin or the client `~` console — complete with a help entry and auto-complete. A command doesn't need a module; create it at the top level and it's auto-unregistered on unload:

```lua
SCriPt.Command{
    type = CommandType.Client,              -- A client (~) command
    name = 'cassiewords',
    aliases = { 'cwords' },
    description = 'Get a list of words CASSIE can say.',
    permission = '',                         -- No permission required
    execute = function(args, sender)
        return {
            response = table.concat(CassieWords.GetAllWords(), ', '),
            result = true
        }
    end
}
```

See the [Commands](https://github.com/tayjay/SCriPt/wiki/Commands) page for the full command reference (including the older positional form).

## Sharing code with a library

Put reusable helpers in `Scripts/lib` and `require` them — the exact same shape as a script. Create `Scripts/lib/announce.lua`:

```lua
local announce = {}

function announce.toScps(message)
    for _, p in pairs(Players.ByTeam("SCPs")) do
        p.SendBroadcast(message, 5)
    end
end

return announce
```

Then use it from a script in `Scripts/global`:

```lua
local announce = require("announce")

local motd = {}

function motd.load()
    Events.Server.RoundStarted.add(function()
        Timing.CallDelayed(1, function()
            announce.toScps("Happy hunting!")
        end)
    end)
end

return motd
```

See the [Libraries](https://github.com/tayjay/SCriPt/wiki/Libraries) page for more.

## Passing tables and enum names

Thanks to [type conversions](https://github.com/tayjay/SCriPt/wiki/Type-Conversions), you can pass Lua tables where Unity types are expected, and enum names as strings:

```lua
SCriPt.Command{
    type = CommandType.RemoteAdmin,
    name = 'tpup',
    description = 'Teleport yourself 5 metres up and become a Tutorial.',
    permission = 'script.tpup',
    execute = function(args, sender)
        local player = sender.Player
        if player == nil then
            return { response = 'Run this in-game.', result = false }
        end
        player:SetRole("Tutorial")                 -- string -> RoleTypeId
        local p = player.Position
        player.Position = { p.x, p.y + 5, p.z }    -- table -> Vector3
        return { response = 'Up you go!', result = true }
    end
}
```

## Persisting data

Use the [Data](https://github.com/tayjay/SCriPt/wiki/Data) store to keep values (including tables) between restarts:

```lua
local stats = {}
stats.data = Data.Get('stats')

function stats.onRoundEnded()
    stats.data['rounds_played'] = (stats.data['rounds_played'] or 0) + 1
    print("Rounds played so far: " .. stats.data['rounds_played'])
end

function stats.load()
    Events.Server.RoundEnded.add(stats.onRoundEnded)
end

return stats
```
