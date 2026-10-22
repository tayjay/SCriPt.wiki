The following are global variables that can be accessed from anywhere in the code.

### AdminToys
For spawning and interacting with Admin Toys. These are Unity primitive or custom objects that can be spawned in the game such as cubes, spheres, lights, speakers, and NPC toys.

| Type               | Function                      | Arguments                                                                                                                     |
|--------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| TextToy            | AdminToys:SpawnText            | Vector3 position <br/> Quaternion rotation <br/> string text                                                                 |
| LightSourceToy     | AdminToys:SpawnLightSource     | Vector3 position <br/> float intensity <br/> Color? color <br/> float range                                                   |
| ShootingTargetToy  | AdminToys:SpawnShootingTarget  | Vector3 position <br/> Quaternion rotation <br/> Vector3 scale                                                                |
| SpeakerToy         | AdminToys:SpawnSpeaker         | Vector3 position <br/> Quaternion rotation <br/> Vector3 scale                                                                |
| CapybaraToy        | AdminToys:SpawnCapybara        | Vector3 position <br/> Quaternion rotation <br/> Vector3 scale <br/> bool collidable                                          |
| PrimitiveObjectToy | AdminToys:SpawnPrimitiveObject | PrimitiveType type <br/> Vector3 position <br/> Quaternion rotation <br/> Vector3 scale <br/> Color color <br/> bool collidable |

---

### Timing
For managing delayed and repeated code execution inside scripts.

| Type            | Function                        | Arguments                                                                                                   |
|-----------------|----------------------------------|-------------------------------------------------------------------------------------------------------------|
| CoroutineHandle | Timing:CallDelayed           | float delay <br/> Closure closure                                                                           |
| CoroutineHandle | Timing:CallDelayed           | float delay <br/> Closure closure <br/> object[] args                                                       |
| CoroutineHandle | Timing:CallCoroutine         | Closure closure                                                                                             |
| CoroutineHandle | Timing:CallCoroutine         | Closure closure <br/> object[] args                                                                         |
| CoroutineHandle | Timing:RunCoroutine          | Closure closure                                                                                             |
| CoroutineHandle | Timing:RunCoroutine          | Closure closure <br/> object[] args                                                                         |
| CoroutineHandle | Timing:CallContinuously      | float timeframe <br/> Closure closure                                                                       |
| CoroutineHandle | Timing:CallContinuously      | float timeframe <br/> Closure closure <br/> object[] args                                                   |
| CoroutineHandle | Timing:CallPeriodically      | float timeframe <br/> float period <br/> Closure closure                                                    |
| CoroutineHandle | Timing:CallPeriodically      | float timeframe <br/> float period <br/> Closure closure <br/> object[] args                                |
| void            | Timing:Kill                  | CoroutineHandle handle                                                                                      |
| void            | Timing:KillCoroutine         | CoroutineHandle handle                                                                                      |
| float           | Timing:WaitForSeconds        | float seconds                                                                                                |

---

### Data
For storing and retrieving persistent custom script data.

| Type          | Function                 | Arguments          |
|---------------|--------------------------|--------------------|
| LuaCustomData | Data:Get                  | string name        |

---

### DeadmanSwitch
For controlling the warhead deadman switch system.

| Type    | Function               | Arguments      |
|---------|------------------------|----------------|
| void    | DeadmanSwitch:Initiate  | float addDelay |
| void    | DeadmanSwitch:Disable   |                |
| void    | DeadmanSwitch:Enable    |                |

---

### Decon
For controlling LCZ decontamination.

| Type | Function        | Arguments |
|------|-----------------|-----------|
| void | Decon:Disable   |           |
| void | Decon:Force     |           |
| void | Decon:Reset     |           |

---

### Dummy
For spawning and controlling dummy players for testing and events.

| Type   | Function          | Arguments                         |
|--------|-------------------|-----------------------------------|
| Player | Dummy:Spawn       | string name                       |
| Player | Dummy:Remove      | Player dummy                      |
| Table  | Dummy:GetDummyActions | Player dummy                  |
| float  | Dummy:Action      | Player dummy <br/> string action  |
| void   | Dummy:ActionSequence | Player dummy <br/> Table sequence |

---

### Events
For accessing all scriptable event handlers.

Event categories are accessed as `Events.<Category>`, and are discovered automatically from LabAPI — new categories appear without a plugin update. The common ones, with their nickname aliases, are:

| Category | Aliases |
|----------|---------|
| `Events.Server` | |
| `Events.Player` | |
| `Events.Warhead` | |
| `Events.Objective` | |
| `Events.Scp049` | `Events.Doctor` |
| `Events.Scp0492` | `Events.Zombie` |
| `Events.Scp079` | |
| `Events.Scp096` | `Events.ShyGuy` |
| `Events.Scp106` | `Events.Larry` |
| `Events.Scp127` | |
| `Events.Scp173` | `Events.Peanut` |
| `Events.Scp914` | |
| `Events.Scp939` | `Events.Dog` |
| `Events.Scp3114` | `Events.Skeleton` |

See the [Events](https://github.com/tayjay/SCriPt/wiki/Events) page for the full list of events and their arguments.

---

### Http
For making outbound HTTP requests. **Disabled by default** — set `http_enabled` in the config. See [HTTP Requests](https://github.com/tayjay/SCriPt/wiki/Http-Requests) for the full lifecycle guide.

| Type | Function   | Arguments                                                                     |
|------|------------|-------------------------------------------------------------------------------|
| void | Http.Get   | string url <br/> Closure callback                                             |
| void | Http.Post  | string url <br/> string body <br/> Closure callback                           |
| void | Http.Post  | string url <br/> string body <br/> string contentType <br/> Closure callback  |

The callback receives `(success, body, status)` and runs on the main thread once the response arrives.

---

### Lobby
For controlling the pre-game lobby.

| Type | Function     | Arguments |
|------|--------------|-----------|
| void | Lobby:Lock   |           |
| void | Lobby:Unlock |           |

---

### New
For creating new Unity value types from Lua.

| Type | Variable    | Interaction |
|------|-------------|-------------|
| Func | New:Vector3 | Static      |
| Func | New:Vector2     | Static      |
| Func | New:Quaternion  | Static      |
| Func | New:Color       | Static      |

> You can often skip `New` entirely: a Lua table like `{x=1, y=2, z=3}` (or `{1, 2, 3}`) is automatically converted to a `Vector3`/`Vector2`/`Quaternion`/`Color` wherever one is expected, and enum values can be passed as strings. See [Type Conversions](https://github.com/tayjay/SCriPt/wiki/Type-Conversions).

---

### Players
For retrieving and filtering players. The filters return a Lua table you can iterate with `ipairs`/`pairs` (and `#` for the count).

| Type                        | Function       | Arguments         |
|-----------------------------|----------------|-------------------|
| IReadOnlyCollection<Player> | Players.List   |                   |
| IReadOnlyCollection<Player> | Players.All    |                   |
| IReadOnlyCollection<Player> | Players.ByRole | RoleTypeId role   |
| IReadOnlyCollection<Player> | Players.ByTeam | Team team         |
| IReadOnlyCollection<Player> | Players.ByZone | FacilityZone zone |
| Player                      | Players.Random |                   |

`Players.List` excludes the server host. For identity lookups, use LabAPI's own `Player.Get(...)` overloads (by player id, user id, net id, ReferenceHub) and `Player.GetByDisplayName(...)` / `Player.GetByNickname(...)`. The old `Players.ByName`/`ByUserId`/`ById`/`ByNetId`/`ByReferenceHub` still work but are **deprecated** and will be removed in a future version.

---

### Round
The `Round` global resolves to LabAPI's own `Round` wrapper — round state and control (start/end/restart, lock state, duration, etc.). See [Autocomplete](https://github.com/tayjay/SCriPt/wiki/Autocomplete) for its available members. If you need the raw target count, it's `RoundSummary.singleton.Network_targetCount`.

---

### SCriPt
For creating modules, commands, and registering types in SCriPt.

| Type             | Function      | Arguments                                                                                                                        |
|------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------|
| LuaModule        | SCriPt:Module | string name                                                                                                                      |
| LuaModule        | SCriPt:Mod           | string name                                                                                                                      |
| LuaCustomCommand | SCriPt:Command       | CommandType type <br/> string name <br/> string[] aliases <br/> string description <br/> string permission <br/> Closure execute |
| LuaCustomSettings | SCriPt:Settings | Table settings <br/> Closure callback                                                                                            |
| void             | SCriPt:RegisterType  | string typeName                                                                                                                  |

---

### Server
The `Server` global resolves to LabAPI's own static `Server` wrapper. It exposes the full server API — `Server.PlayerCount`, `MaxPlayers`, `Tps`, `Port`, `IpAddress`, `FriendlyFire`, `ServerListName`, `SendBroadcast(...)`, `Restart()`, `Shutdown()`, `BanPlayer(...)`, `KickPlayer(...)`, `RunCommand(...)`, and more. See [Autocomplete](https://github.com/tayjay/SCriPt/wiki/Autocomplete) for the available members.

> The SCriPt-specific server-admin escape hatches moved to the [Admin](#admin) global below.

---

### Admin
SCriPt-specific server-admin helpers that aren't part of LabAPI's `Server` wrapper.

| Type         | Member             | Arguments / Notes                                                |
|--------------|--------------------|------------------------------------------------------------------|
| List<Player> | Admin.RemoteAdmins | (get) players who currently have RemoteAdmin access              |
| string       | Admin.RACommand    | string command — runs a RemoteAdmin command as the server console |
| string       | Admin.RACommandAs  | string command <br/> Player player                               |
| string       | Admin.LACommand    | string command — runs a server-console command                   |

> `Admin.RACommand`, `Admin.RACommandAs`, `Admin.LACommand`, and `Server.RunCommand` require the `full_access` config option. See the [Dangerous](https://github.com/tayjay/SCriPt/wiki/Dangerous) page.

### Settings
For creating Server Specific Settings.

| Type   | Function         | Arguments                                                                                                           |
|--------|------------------|---------------------------------------------------------------------------------------------------------------------|
| SSButton | `Settings:Button` | string name, <br/> string buttonText, <br/> string hint = nil                                                       |
| SSGroupHeader | `Settings:GroupHeader` | string label, <br/> string hint = nil                                                                               |
| SSTextArea | `Settings:TextArea` | string content                                                                                                      |
| SSDropdownSetting | `Settings:Dropdown` | string label, <br/> string[] options, <br/> int selectedIndex, <br/> string hint = nil                              |
| SSKeybindSetting | `Settings:Keybind` | string label, <br/> KeyCode defaultKey = KeyCode.None, <br/> string hint = nil                                      |
| SSPlaintextSetting | `Settings:Plaintext` | string label, <br/> string content, <br/> string hint = nil, <br/> ContentType contentType = ContentType.Standard   |
| SSSliderSetting | `Settings:Slider` | string label, <br/> float minValue, <br/> float maxValue, <br/> float defaultValue, <br/> string hint = nil         |
| SSTwoButtonsSetting | `Settings:TwoButtons` | string label, <br/> string buttonAText, <br/> string buttonBText, <br/> defaultIsB = false, <br/> string hint = nil |
| ServerSpecificSettingBase | `Settings:GetSettingOfPlayer` | Player player, <br/> int id |

### Time
For retrieving server and round time.

| Type         | Variable             | Interaction |
|--------------|----------------------|-------------|
| long | Time.ServerTimeUtc   | Get         |
| long | Time.ServerTimeLocal | Get         |
| double | Time.RoundDuration        | Get         |
| DateTime | Time.ServerDateTimeUtc | Get         |
| DateTime | Time.ServerDateTimeLocal | Get         |
| TimeSpan | Time.RoundTimeSpan | Get         |

| Type   | Function         | Arguments                            |
|--------|------------------|--------------------------------------|
| TimeSpan | Time:MillisecondsToTimeSpan | long milliseconds                |
| TimeSpan | Time:SecondsToTimeSpan      | double seconds                     |


### Warhead
The `Warhead` global resolves to LabAPI's own `Warhead` wrapper — Alpha Warhead control (start/stop, lever, cooldown/detonation times, lock state). See [Autocomplete](https://github.com/tayjay/SCriPt/wiki/Autocomplete) for its available members.

---

### CassieWords
CASSIE word helpers for scripts. To make CASSIE speak, use the `Cassie` or `Announcer` LabAPI wrapper (`Cassie.Message(...)`, `Cassie.GlitchyMessage(...)`, `Cassie.IsSpeaking`).

| Type     | Function                | Arguments   |
|----------|-------------------------|-------------|
| string[] | CassieWords.GetAllWords |             |
| bool     | CassieWords.IsValidWord | string word |
