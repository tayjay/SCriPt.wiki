Everything that your script has done so far is lost when the server restarts. If you want to keep data around between restarts, you need to save it to a file. This is called persistence. Here is an example of how you can save data to a file and load it back up when the server starts.

## Saving
The plugin handles this automatically. Any change made to the store returned by `Data.Get(...)` is written to a JSON file in the `Data` folder, named after the key you passed to `Get`.
No manual saving is required. Writes are **debounced** — a burst of changes is coalesced into a single write a moment later, and any pending changes are flushed automatically when scripts reload or the plugin shuts down.


## Immutable Data
If you want to store data that should only be set once (such as config defaults), prefix the key with an underscore `_` or a dot `.`. Once set, that key can no longer be overwritten — later assignments to it are silently ignored. For example:

```lua
local data = Data.Get('config_example')
data['_enabled'] = true -- Set once; further writes to '_enabled' are ignored
```


## Example

```lua
local storage_example = {}
storage_example.data = Data.Get('storage_example')

function storage_example.onWaitingForPlayers()
    -- Increment the count whenever a new round is starting up
    if storage_example.data['count'] == nil then
        storage_example.data['count'] = 0
    end
    storage_example.data['count'] = storage_example.data['count'] + 1
    print("Waiting for players has happened " .. storage_example.data['count'] .. " times.")
end

function storage_example.load()
    Events.Server.WaitingForPlayers.add(storage_example.onWaitingForPlayers)
end

return storage_example
```

## What you can store
The store is backed by JSON, so values must be JSON-friendly. When you assign a value it is copied into the store. The following types are supported:
- String
- Number (int/float/double)
- Boolean
- Table (including nested tables — they are copied in automatically)
- Nil (removes the key)

Functions, coroutines, and userdata (Players, Vectors, etc.) **cannot** be stored and will raise an error. Store a plain representation instead — for example, save a player's `UserId` string rather than the `Player` object.

### Storing a table
Whole tables (including nested ones) can be stored in a single assignment:

```lua
local data = Data.Get('table_example')

data['last_round'] = {
    winner = 'ClassD',
    duration = 320,
    survivors = { 'Alice', 'Bob' }
}

-- Read it back later:
print(data['last_round'].winner)
```

### Nested writes — use `Set` / `Get`

**Reading** nested values works as you'd expect: `data['last_round'].winner` or `data['last_round']['survivors'][1]`.

**Writing directly into a nested table is not saved**, though. The store only notices a write when you assign through `Data.Get(...)[key]` at the *top level*. A nested in-place assignment changes the table in memory but never marks the store dirty, so the change can be lost on the next restart:

```lua
local data = Data.Get('match')
data['score'] = {}            -- top-level write → saved
data['score']['team_a'] = 5   -- NESTED in-place write → NOT reliably saved!
```

For nested writes, use the store's **`Set(path, value)`** method. It walks the path, creates any missing intermediate tables, and marks the store dirty so the change persists:

```lua
local data = Data.Get('match')

data:Set({ 'score', 'team_a' }, 5)   -- builds score = { team_a = 5 } and saves
data:Set({ 'score', 'team_b' }, 3)

local a = data:Get({ 'score', 'team_a' })   -- 5
```

- `path` is a single key (`data:Set('score', {})`) **or** a list of keys for nested access.
- **`Get(path)`** is nil-safe: it returns `nil` if any step along the path is missing, instead of erroring like `data['score']['team_a']` would when `score` is absent.
- The immutable-key rule (`_`/`.` prefix = set-once) applies to the **leaf** key of the path.

> Equivalent without `Set`: read–modify–**write back** at the top level — `local s = data['score']; s.team_a = 5; data['score'] = s`. `Set` is the cleaner, persistence-safe version.

> Building scripts in the [Script Builder](https://github.com/tayjay/SCriPt/wiki/Script-Builder)? The **Tables** category has *create table*, *get key*, and *set key* blocks, and the Data store's indexer (`Data.Get("x")["info"] = …`) and `Set`/`Get` path blocks generate exactly the code above.

