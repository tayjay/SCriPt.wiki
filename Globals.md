The following are global variables that can be accessed from anywhere in the code.

Globals can be accessed from anywhere in your code

### AdminToys
For spawning and interacting with Admin Toys. These are Unity Primitive objects that can be spawned in the game such as cubes, spheres, and lights.

| Type            | Function          | Arguments                                                                               |
|-----------------|-------------------|-----------------------------------------------------------------------------------------|
| TextToy         | AdminToys:SpawnText | Vector3 position <br/>Quaternion rotation <br/>string text                              |
| LightSourceToy  | AdminToys:SpawnLightSource | Vector3 position <br/>float intensity = 1f <br/>Color color = nil <br/>float range =10f |



### Cassie
For interacting with the in-game announcer.

| Type | Variable          | Interaction |
| --- |-------------------|-------------|
 | bool | Cassie.IsSpeaking | Get |

| Type | Function               | Arguments                                                                                                               |
| --- |------------------------|-------------------------------------------------------------------------------------------------------------------------|
| void | Cassie:Message         | _string_ **words** <br/>_bool_ **makeHold** = true <br/>_bool_ **makeNoise** = true <br/>_bool_ **isSubtitles** = false |
| void | Cassie:GlitchyMessage  | string message <br/>float glitchChance <br/>float jamChance                                                             |
| bool | Cassie:IsValidWord     | string word                                                                                                             |
| bool | Cassie:IsValidSentence | string sentence                                                                                                         |

### Timing
For creating and managing coroutines.

*See [Coroutines](https://github.com/tayjay/SCriPt/wiki/Coroutines) for more info*

| Type | Function             | Arguments                                         |
|------|----------------------|---------------------------------------------------|
| CoroutineHandle | Timing:CallDelayed   | float delay <br/>Function action                  |
| CoroutineHandle | Timing:CallDelayed   | float delay <br/>Function action <br/>object[] args |
| CoroutineHandle | Timing:CallCoroutine | Function action                                    |
| CoroutineHandle | Timing:CallCoroutine | Function action <br/>object[] args                 |
| void | Timing:KillCoroutine | CoroutineHandle handle |
| void | Timing:Kill | CoroutineHandle handle |

### Decon
For interacting with the LCZ decontamination sequence.

| Type  | Function      | Arguments |
|-------|---------------|-----------|
 | void  | Decon:Disable |          |
| void  | Decon:Force   |           |
| void  | Decon:Reset  |           |

### Events
For subscribing to events.

*See [Events Section](https://github.com/tayjay/SCriPt/wiki/Events) for more info*

### Lobby
For interacting with the lobby.

### New
For creating new objects.

### Round
For interacting with the round.

### SCriPt
For creating and managing scripts.

### DeadmanSwitch / DMS
For interacting with the deadman switch.


### Player
A helper for interacting with players.

### Server
For interacting with the server.

| Type         | Variable | Interaction |
|--------------|----------|-------------|
| int          | PlayerCount | Get         |
| bool         | FriendlyFire | Get/Set     |
| List(Player) | Players | Get         |
| List(Player) | RemoteAdmins | Get         |
| double       | Tps | Get         |
| double       | Frametime | Get         |
| string       | IpAddress | Get         |
| string       | Port | Get         |
| string       | Name | Get         |
| bool         | StreamingAllowed | Get |
| bool         | IdleModeAvailable | Get/Set |
| bool         | PauseIdleMode | Get/Set         |
| bool         | IdleModeActive | Get    |


| Type | Function             | Arguments                          |
|------|----------------------|------------------------------------|
| string | Server:RACommand     | string command                     |
| string | Server:RACommandAs   | string command <br/> Player player |
| void | Server:LACommand     | string command                     |
| void | Server:Restart       |                                    |
| void | Server:Shutdown      |                                    |
| void | Server:SendBroadcast | string message <br/>float duration |


### Data
For interacting with persistent storage.

*See [Data Section](https://github.com/tayjay/SCriPt/wiki/Data) for more info*

| Type  | Function   | Arguments                               |
|-------|------------|-----------------------------------------|
| Table | Data:Get   | string key |


### Warhead
For interacting with the warhead.

| Type | Variable | Interaction |
|------|----------|-------------|
| float | Warhead.DetonationTimer | Get/Set     |
| bool | Warhead.LeverStatus | Get/Set     |

| Type | Function       | Arguments |
|------|----------------|-----------|
| void | Warhead:Start  | |
| void | Warhead:Stop   | |
| void | Warhead:Lock   | |
| void | Warhead:Unlock | |
| void | Warhead:Shake  | |

