## Readding Skeleton

I miss the Skeleton from Halloween 2023, so I want to add a chance that a player can spawn as Scp3114 at the start of the game. There are plugins that do this already, see my "TTAddons". But let's try it ourselves.

```lua 
-- Start by creating a table to hold our functions
scp3114 = {}

-- Load function, called when the script is loaded
function scp3114:load()
    -- Add the function to the event
    Events.Server.RoundStarted:add(scp3114.onRoundStarted)
end

-- Unload function, called when the script is unloaded
function scp3114:unload()
    -- Remove the function from the event
    Events.Server.RoundStarted:remove(scp3114.onRoundStarted)
end

-- Function called when the round starts
function scp3114:onRoundStarted()
    -- Get a random number between 1 and 100
    local chance = math.random(1, 100)
    -- If the number is less than or equal to 25
    if chance <= 25 then
        -- Get a random player
        local player = Player.GetRandom()
        -- Change the player's role to Scp3114
        player:ChangeRole('Scp3114')
    end
 
    -- This will unregister the event, so it doesn't trigger again. If you want this to continue through restarts you can remove this line.
    self:unload()
end
```

Put this in a file ```Scp3114.lua```. Now you have a choice
- Place the file in ```Scripts/AutoLoad``` and it will run when the server starts. If you do this I suggest removing the self:unload() line.
- Place the file directly in ```Scripts```. Run it using RemoteAdmin in the lobby if you only want to add him once in awhile. ```script load Scp3114.lua```

## Custom Commands

Technically, this plugin can create custom command, both general player and RemoteAdmin. Let's try an example:

Let's do something simple, a command that lets any player send a 1 word CASSIE anncouncement. 

```lua
-- Start by creating a table to hold our functions
cassie = {}

-- Load function, called when the script is loaded
function cassie:load()
    -- Add the function to the event
    Events.Command.PlayerGameConsoleCommandExecuted:add(cassie.onPlayerGameConsoleCommandExecuted)
end

-- Unload function, called when the script is unloaded
function cassie:unload()
    -- Remove the function from the event
    Events.Command.PlayerGameConsoleCommandExecuted:remove(cassie.onPlayerGameConsoleCommandExecuted)
end

-- Function called when a player uses a command
function cassie:onPlayerGameConsoleCommandExecuted(args)
    -- Check if the command is !cassie
    if args.Command == "!cassie" then
        if args.Arguments.Length ~= 1 then
            -- Send a response to the player if the command is invalid
            args.Response = "Usage: !cassie <word>"
            args.Result = false
            return
        end
        -- Get the message the player wants to send
        local message = args.Arguments[1]
        -- Check if the message is valid
        if Cassie:IsValidWord(message) then
            -- Send the message through Cassie
            -- message, makeHold, makeNoise, isSubtitles
            Cassie:Message(message,true, false, true)
            -- Send a response to the player
            args.Response = "Message sent to Cassie."
            args.Result = true
        else
            -- Send a response to the player if the message is invalid
            args.Response = "Invalid message."
            args.Result = false
        end
    end
end
```

Now if a player uses the `~` console, they can type ```!cassie <word>``` and it will be sent to Cassie. I wouldn't recommend using the command on a large server, but it works as an example.