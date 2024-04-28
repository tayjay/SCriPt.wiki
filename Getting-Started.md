This is the start

## Setting up your environment

These instructions will guide you through setting up a new SCP:SL server locally for testing. If you already have a server with EXILED installed jump to Step 4 to the plugin specific instructions.

1. First off, if you don't have one, we need a game server to run this on. This can be your local computer if you want. Follow [NorthWood's Instructions](https://en.scpslgame.com/index.php?title=Guide:Hosting_a_server) to setup a local SCP:SL server. 
2. Then install the latest [EXILED](https://github.com/Exiled-Team/EXILED) version.
3. Add your SteamID to the Owner permission on the server so you can run commands.
4. Get the latest version of the SCriPt.dll plugin from the releases page and place it in your EXILED plugins folder.
5. Get the latest release of [MoonSharp.Interpreter.dll](https://github.com/moonsharp-devs/moonsharp/releases/latest) (Currently 2.0.0.0) from their releases page and place it in your EXILED plugins "dependencies" subfolder.
6. Run the server once, then check the directory where you ran the `LocalAdmin` file. You should see a `Scripts` folder. This is where you will place your lua scripts.
7. Make sure you can connect to the server. Direct Connect to ```127.0.0.1``` if it's running on your local computer.


## Scripts Structure

If you check the "Scripts" folder, you will see a few folders. Here's how they work:

- **Global**: These scripts are ran when any script is loaded, and are meant to be used for custom global variables and functions.
- **AutoLoad**: These scripts are ran when the server starts, all scripts in this folder run in the same context, and can talk to eachother if needed.
- Anything in the root of the "Scripts" folder will not be ran automatically, they can be triggered in RemoteAdmin but someone with the "SCriPt.Execute" permission. They are ran in a seperate context from the AutoLoad files.

## Hello World

Like any good programming tutorial, let's start with a "Hello World" script. Create a new file in the "Scripts/AutoLoad" folder called "HelloWorld.lua" and put the following code in it:

```lua
print('Hello, World!')
```

When you launch the server, you will see ```[Info] [Lua] Hello, World!``` in the console. It doesn't do anything fancy, but if you see this then you're ready to proceed.

## Writing your first script

The start of any good project is a plan. What do you want to do? In this example I want the server to automatically do the following:
- When a player joins, they are greeted with a message

Simple enough, a good way to structure your idea is to keep the event based nature of this plugin in mind, for example:
- When X happens, do Y

Let's look at the code that will do this and break it down. Create a new file in the "Scripts/AutoLoad" folder called "HelloUser.lua" and put the following code in it:

```lua
hello_user = {}

function hello_user:load()
 Events.Player.Joined:add(hello_user.onPlayerJoined)
end

function hello_user:unload()
 Events.Player.Joined:remove(hello_user.onPlayerJoined)
end

function hello_user:onPlayerJoined(args)
    Server:Broadcast("Welcome to the server, " .. args.Player.Nickname .. "!")
    print("Player " .. args.Player.Nickname .. " has joined the server.")
end
```
Most of this code is boilerplate, but let's break it down:
- ```hello_user = {}``` creates a table to hold our functions. It's best practice to keep all your functions in a table to avoid conflicts with other scripts. The table name can be any unique name you want.
- ```hello_user:load()...``` and ```hello_user:unload()``` are special functions that are called when the script is loaded and unloaded. This is where you should add and remove your event listeners. They are **automatically** called when the scripts loads and unloads.
- ```Events.Player.Joined:add(self.onPlayerJoined)``` adds the ```onPlayerJoined``` function to the Player.Joined event. This means that when a player joins the server, the onPlayerJoined function will be called.
- ```function hello_user:onPlayerJoined(args)``` is the function that will be called when a player joins the server. It takes a single argument, args, which contains information about the player that joined.
- ```Server:Broadcast("Welcome to the server, " .. args.Player.Nickname .. "!")``` sends a message to all players on the server welcoming the new player.

Now, when a player joins the server, a broadcast message will be sent welcoming them to the server. The print function is used so you can see it happen in the console too.

## Another Example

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

## Custom Commands?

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

## Using other Plugins

I am currently working on an API that will allow developers to add events and globals to your code.
For now though, as long as whatever you need to do can be ran by in the RA console you can use the following:

    Server:RACommand("command")

Variables from your Lua code can be concatenated onto the command as needed, such as PlayerIDs.
