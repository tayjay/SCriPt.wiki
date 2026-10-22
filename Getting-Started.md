## Setting up your environment

These instructions will guide you through setting up a new SCP:SL server locally for testing. If you already have a LabAPI server, jump to Step 3 for the plugin-specific instructions.

1. First off, if you don't have one, we need a game server to run this on. This can be your local computer if you want. Follow [NorthWood's Instructions](https://en.scpslgame.com/index.php?title=Guide:Hosting_a_server) to setup a local SCP:SL server.
2. Make sure LabAPI is installed on the server.
3. Download `SCriPt.dll` from the latest release and place it in your LabAPI plugins folder (usually `/LabAPI/plugins/global/`).
   - MoonSharp is **bundled inside the plugin** and loaded automatically on startup — you do **not** need to download or install it separately. If you have an old `MoonSharp.Interpreter.dll` sitting in `/LabAPI/dependencies/`, delete it so the bundled (correct) version is used.
4. Run the game and check there were no errors in the console.
5. Begin writing Lua scripts in the `/LabAPI/SCriPt/Scripts/global/` directory (see Scripts Structure below).
6. Make sure you can connect to the server. Direct Connect to ```127.0.0.1``` if it's running on your local computer.

> **Tip:** Set up editor autocomplete before you start writing. Install the **Lua** extension in VS Code and open the `LabAPI/SCriPt/Scripts` folder — SCriPt generates IntelliSense for the entire API automatically. See [Autocomplete](https://github.com/tayjay/SCriPt/wiki/Autocomplete).

> **Prefer not to write Lua by hand?** The [Script Builder](https://github.com/tayjay/SCriPt/wiki/Script-Builder) is a browser-based, drag-and-drop editor that generates SCriPt-ready Lua from your server's live API. Run `script blockly` in the server console to export your API file, load it into the Builder, and build visually.


## Scripts Structure

If you check the `SCriPt` folder, you will see a few folders. Here's how they work:

- **Data**: This folder holds persistent data for your scripts. See the [Data](https://github.com/tayjay/SCriPt/wiki/Data) page for more information.
- **Docs**: This folder contains automatically generated documentation through the `lua docs` command. It is used to simplfy the process of writing these docs, but feel free to give it a run.
- **Scripts**: This folder is where you will write your scripts. Each script should be in its own file, and the file name should match the script name (e.g. a script called `HelloWorld` lives in `HelloWorld.lua`). It contains a few sub-folders:
  - **global**: Scripts here load on **every** server/port. This is where most of your scripts go.
  - **&lt;port&gt;**: A folder named after a port number (e.g. `7777`) loads only on that specific server. Useful when running multiple servers from one install.
  - **lib**: Shared library modules that scripts pull in with `require(...)`. Files here are **not** run on their own — see the [Libraries](https://github.com/tayjay/SCriPt/wiki/Libraries) page.
  - **.definitions**: Auto-generated API definitions that power editor autocomplete (appears after the first run). See [Autocomplete](https://github.com/tayjay/SCriPt/wiki/Autocomplete) — don't edit these by hand.

## Hello World

Like any good programming tutorial, let's start with a "Hello World" script. Create a new file in the `Scripts/global` folder called `HelloWorld.lua` and put the following code in it:

```lua
print('Hello, World!')
```

When you launch the server, you will see ```[INFO] [SCriPt] [Lua-HelloWorld] Hello, World!``` in the console. It doesn't do anything fancy, but if you see this then you're ready to proceed.

## Writing your first script

The start of any good project is a plan. What do you want to do? In this example I want the server to automatically do the following:
- When a player joins, they are greeted with a message

Simple enough, a good way to structure your idea is to keep the event based nature of this plugin in mind, for example:
- When X happens, do Y

Let's look at the code that will do this and break it down. Create a new file in the `Scripts/global` folder called `HelloUser.lua` and put the following code in it:

```lua
-- A script is written like a Lua library: make a table, add functions, and return it.
local hello_user = {}

-- Event callbacks take a single 'args' parameter, so define them with a DOT (.), not a colon (:).
-- A colon adds a hidden 'self' parameter, and your 'args' would arrive as nil.
function hello_user.onPlayerJoined(args)
    Server.SendBroadcast("Welcome to the server, " .. args.Player.DisplayName .. "!", 5)
    print("Player " .. args.Player.DisplayName .. " has joined the server.")
end

-- load() is called automatically after the script loads. Register your event listeners here.
function hello_user.load()
    Events.Player.Joined.add(hello_user.onPlayerJoined)
end

return hello_user
```
Most of this code is boilerplate, but let's break it down:
- ```local hello_user = {}``` creates a table to hold your functions, and the file ends with ```return hello_user``` — the exact same shape as a reusable [library](https://github.com/tayjay/SCriPt/wiki/Libraries). SCriPt picks up the returned table as your script's module.
- ```hello_user.load()``` is an optional function called **automatically** after the script loads — the place to register event listeners. There is also an optional ```hello_user.unload()``` for extra cleanup, but it's rarely needed (events are auto-removed; see below).
- ```Events.Player.Joined.add(hello_user.onPlayerJoined)``` subscribes ```onPlayerJoined``` to the Player.Joined event. The subscription is **automatically removed when the script unloads**, so you usually don't need an unload function just to clean up events.
- ```function hello_user.onPlayerJoined(args)``` is called when a player joins. It takes a single ```args``` parameter holding the event data. **Define event callbacks with a dot (`.`)** — a colon (`:`) adds a hidden ```self``` parameter and your ```args``` would arrive as ```nil```.
- ```Server.SendBroadcast(...)``` sends a broadcast to everyone, welcoming the new player.

> The older `mod = SCriPt.Module('HelloUser')` style (with `mod.on(...)`) still works, but returning a table is the preferred, library-consistent convention.

### Writing it without a wrapper table

You don't actually *need* the table or `load()`. SCriPt automatically removes a script's events, commands, settings, coroutines, and dummies when it unloads, so you can register everything **directly at the top of the file**. The whole `HelloUser.lua` above can simply be:

```lua
Events.Player.Joined.add(function(ev)
    Server.SendBroadcast("Welcome to the server, " .. ev.Player.DisplayName .. "!", 5)
    print(ev.Player.DisplayName .. " has joined the server.")
end)
```

That's the entire script — it registers the listener the moment the file loads, and the subscription is cleaned up on unload like any other. An inline `function(ev) ... end` is also free of the dot‑vs‑colon pitfall (that only affects named `mod:fn` functions). This top‑level style is the simplest option for most scripts — and it's exactly what the [Script Builder](https://github.com/tayjay/SCriPt/wiki/Script-Builder) generates.

Keep the returned‑table form when you want a `load()` that runs *after* the whole file is defined (e.g. to reference helpers declared further down) or an `unload()` for custom teardown the framework can't do for you. The two styles mix freely.

Now, when a player joins the server, a broadcast message will be sent welcoming them. The print function is used so you can see it happen in the console too.

For more real examples of scripts check out the [Example Scripts Page](https://github.com/tayjay/SCriPt/wiki/Example-Scripts)

## Using other Plugins

See the [Extensions](https://github.com/tayjay/SCriPt/wiki/Extensions) page for information on how to use other plugins in your scripts.

You can always call RemoteAdmin commands using the `Admin.RACommand("command")` function (note: this requires the `full_access` config option — see the [Dangerous](https://github.com/tayjay/SCriPt/wiki/Dangerous) page). This is limited to what RemoteAdmin commands a plugin exposes, but it's a good start.
