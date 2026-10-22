# Autocomplete (IntelliSense)

SCriPt can give you full editor autocomplete, hover documentation, and parameter hints for the **entire** Lua API — every global, event, wrapper type, enum, and helper that your installed server actually exposes. It works in VS Code through the standard **Lua** extension.

Because the definitions are generated from your *installed* build, they always match the exact LabAPI / game / plugin versions you are running — there is nothing to keep in sync by hand.

## Setup

This is a one-time setup.

1. Install the [**Lua** extension by *sumneko*](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) in VS Code.
2. Run your server once with SCriPt installed (or run the `lua defs` command in the server console). SCriPt writes two things into your scripts folder:
   - `SCriPt/Scripts/.definitions/scribe_api.lua` — the generated API definitions.
   - `SCriPt/Scripts/.luarc.json` — points the Lua extension at those definitions and sets the runtime to Lua 5.2 (the version MoonSharp implements).
3. In VS Code, open the **`LabAPI/SCriPt/Scripts`** folder (File → Open Folder). Opening this exact folder is what lets the extension pick up the `.luarc.json`.

That's it — no manual configuration. Start typing in any `.lua` file and you'll get:

- `Events.Player.` lists every player event; inside `Events.Player.Spawned.add(function(args) args.` lists that event's arguments.
- `Player.`, `Server.`, `Round.`, `Decon.`, `Lobby.` … list their members, with parameter hints and hover docs.
- `RoleTypeId.`, `ItemType.`, `CommandType.` … list enum values.
- `Vector3.zero`, `Color.red`, `New.Vector3(1, 2, 3)` resolve, and vector math like `New.Vector3(0, 1, 0) * 5` type-checks.

## Keeping it up to date

By default, the definitions regenerate **automatically every time the server starts**, so after you update the game, LabAPI, or any plugin, just restart the server (or run `lua defs`) and they refresh to match. New events, types, and enums from those updates show up on their own — no plugin update or hand-written docs required.

## Tips & notes

- The `.definitions` folder is auto-generated — **don't edit `scribe_api.lua` by hand**; your changes are overwritten on the next generation.
- Instance methods use a colon (`player:SetRole(...)`), while static members and event callbacks use a dot (`Player.GetByNickname(...)`, `Events.Player.Joined.add(...)`). The definitions follow the same convention, so the completion guides you to the correct form.
- Vector-like parameters (and settable properties) accept a Lua table as well as the real type — e.g. `New.Vector3(...)` **or** `{0, 1, 0}` / `{x = 0, y = 1, z = 0}`. See [Type Conversions](https://github.com/tayjay/SCriPt/wiki/Type-Conversions).
- If you already have a customized `Scripts/.luarc.json`, startup preserves it; add `"workspace.library": [".definitions"]` to it yourself, or set `overwrite_luarc: true` in the config to let SCriPt manage it. Running `lua defs` replaces an existing file that already references `.definitions`.
- This is editor tooling only and is completely separate from the in-game [VS Code debugger](https://github.com/tayjay/SCriPt/wiki/Debugging) — you can use either or both.

## Configuration

These options in the SCriPt config control generation:

| Option | Type | Default | Description |
|---|---|---|---|
| `generate_definitions` | `boolean` | `true` | Generate the definitions and `.luarc.json` on startup. |
| `definitions_lua_version` | `string` | `Lua 5.2` | Runtime version written to `.luarc.json`. MoonSharp implements Lua 5.2; only change this if you know you need to. |
| `overwrite_luarc` | `boolean` | `false` | Replace an existing `.luarc.json` that doesn't reference the definitions (otherwise a hint is logged and your file is left untouched). |

You can regenerate at any time with the `lua defs` console command (requires the `script.docs` permission) — see [Commands](https://github.com/tayjay/SCriPt/wiki/Commands).
