# `lua` command
- Aliases: `lua`, `script`
- Description: Lua command for executing Lua scripts and commands within the SCriPt environment.

## Subcommands
## `execute`
- Alias: `exec`, `execute`
- Description: Executes some lua code directly.
- Peremission: `script.execute`
- Usage: `lua execute <code>`
## - `reload`
- Alias: `reload`, `rl`
- Description: Reloads the Lua scripts in the LabAPI plugin. This is useful for development purposes when you want to test changes without restarting the server.
- Permission: `script.reload`
- Usage: `lua reload`
## - `list`
- Alias: `list`, `ls`
- Description: Lists all loaded scripts
- Permission: `script.list`
- Usage: `lua list`
## - `docs`
- Alias: `docs`, `documentation`, `docgen`
- Description: Generates documentation for the SCriPt API in the `SCriPt/Docs` directory.
- Permission: `script.docs`
- Usage: `lua docs`
## - `defs`
- Alias: `defs`, `definitions`, `intellisense`
- Description: Generates Lua autocomplete definitions in `SCriPt/Scripts/.definitions` (and `SCriPt/Scripts/.luarc.json`) for editor IntelliSense. See [Autocomplete](https://github.com/tayjay/SCriPt/wiki/Autocomplete).
- Permission: `script.docs`
- Usage: `lua defs`
## - `blockly`
- Alias: `blockly`, `manifest`
- Description: Generates the JSON API manifest (`SCriPt/Scripts/.definitions/blockly_api.json`) that drives the web-based [Script Builder](https://github.com/tayjay/SCriPt/wiki/Script-Builder). Also regenerated automatically on startup by default.
- Permission: `script.docs`
- Usage: `lua blockly`
## - `enable`
- Description: Loads a script by name from the script folders.
- Permission: `script.enable`
- Usage: `lua enable <script_name>`
## - `disable`
- Description: Unloads a currently-loaded script by name.
- Permission: `script.disable`
- Usage: `lua disable <script_name>`
## - `stats`
- Description: Shows performance statistics for a loaded script (requires `enable_performance_stats` in the config). See [Debugging & Diagnostics](https://github.com/tayjay/SCriPt/wiki/Debugging).
- Permission: `script.stats`
- Usage: `lua stats <script_name>`

> Script names are the file name **without** the `.lua` extension (the same names shown by `lua list`).


# Creating Custom Commands
SCriPt allows you to create custom commands that players can use in-game. These commands can be used to perform any action you would like. 

Create a command anywhere in your script — there's no need to wrap it in a module. It's registered when the script loads and automatically unregistered when the script unloads.

The recommended way is the **spec-table** form, which uses named fields so you never have to remember argument order:
```lua
SCriPt.Command{
    type = CommandType.RemoteAdmin,         -- Command Type
    name = 'mycommand',                     -- Name
    aliases = {'mycmd'},                    -- Alternate names
    description = 'Description of my command',
    permission = 'script.mycommand',        -- Permission required
    execute = function(args, sender)        -- Function to run when called
        return {
            response = "Hello from my command!",
            result = true
        }
    end
}
```
Only `name` and `execute` are required; everything else is optional (`type` defaults to `RemoteAdmin`). Keep a reference (`local cmd = SCriPt.Command{...}`) only if you need it later.

The older **positional** form is also still supported — just be careful with the argument order:
```lua
SCriPt.Command(
    CommandType.RemoteAdmin,   -- type
    'mycommand',               -- name
    {'mycmd'},                 -- aliases
    'Description of my command',
    'script.mycommand',        -- permission
    function(args, sender) return { response = "Hello!", result = true } end
)
```
- Available Command Types:
  - `CommandType.RemoteAdmin`
  - `CommandType.Client`
- Name:
  - Any string that doesn't conflict with existing commands.
- Aliases:
  - A list of strings that can be used as alternative names for the command.
- Description:
  - A string that describes what the command does. Is returned in the help command.
- Permission:
  - A string that specifies the permission required to run the command.
  - Leave empty if no permission is required.
- Execute:
  - Define or reference a function that takes two arguments:
    - `args`: A table of the arguments passed to the command. `args[1]` is the first argument **after** the command name, `args[2]` the second, and so on. Use `#args` for the count.
    - `sender`: The sender of the command. `sender.Player` is the `Player` who ran it (nil for the server console), `sender.Name` is their log name, and `sender.Respond(message, success)` sends them a reply.
  - Must return a table with:
    - `response`: A string that will be sent back to the player.
    - `result`: A boolean indicating whether the command was successful or not.