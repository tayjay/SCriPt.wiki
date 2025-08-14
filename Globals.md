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

### Coroutines
For managing delayed and repeated code execution inside scripts.

| Type            | Function                        | Arguments                                                                                                   |
|-----------------|----------------------------------|-------------------------------------------------------------------------------------------------------------|
| CoroutineHandle | Coroutines:CallDelayed           | float delay <br/> Closure closure                                                                           |
| CoroutineHandle | Coroutines:CallDelayed           | float delay <br/> Closure closure <br/> object[] args                                                       |
| CoroutineHandle | Coroutines:CallCoroutine         | Closure closure                                                                                             |
| CoroutineHandle | Coroutines:CallCoroutine         | Closure closure <br/> object[] args                                                                         |
| CoroutineHandle | Coroutines:RunCoroutine          | Closure closure                                                                                             |
| CoroutineHandle | Coroutines:RunCoroutine          | Closure closure <br/> object[] args                                                                         |
| CoroutineHandle | Coroutines:CallContinuously      | float timeframe <br/> Closure closure                                                                       |
| CoroutineHandle | Coroutines:CallContinuously      | float timeframe <br/> Closure closure <br/> object[] args                                                   |
| CoroutineHandle | Coroutines:CallPeriodically      | float timeframe <br/> float period <br/> Closure closure                                                    |
| CoroutineHandle | Coroutines:CallPeriodically      | float timeframe <br/> float period <br/> Closure closure <br/> object[] args                                |
| void            | Coroutines:Kill                  | CoroutineHandle handle                                                                                      |
| void            | Coroutines:KillCoroutine         | CoroutineHandle handle                                                                                      |
| void            | Coroutines:KillAll               |                                                                                                             |
| float           | Coroutines:WaitForSeconds        | float seconds                                                                                                |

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

| Type                | Variable           | Interaction |
|---------------------|--------------------|-------------|
| LuaServerEvents     | Events.Server      | Get         |
| LuaPlayerEvents     | Events.Player             | Get         |
| LuaWarheadEvents    | Events.Warhead            | Get         |
| LuaScp049Events     | Events.Scp049 / Events.Doctor    | Get         |
| LuaScp096Events     | Events.Scp096 / Events.ShyGuy    | Get         |
| LuaScp173Events     | Events.Scp173 / Events.Peanut    | Get         |
| LuaScp106Events     | Events.Scp106 / Events.Larry     | Get         |
| LuaScp939Events     | Events.Scp939 / Events.Dog       | Get         |
| LuaScp0492Events    | Events.Scp0492 / Events.Zombie   | Get         |
| LuaScp914Events     | Events.Scp914             | Get         |
| LuaObjectiveEvents  | Events.Objective          | Get         |
| LuaScp079Events     | Events.Scp079             | Get         |
| LuaScp127Events     | Events.Scp127             | Get         |
| LuaScp3114Events    | Events.Scp3114 / Events.Skeleton | Get       |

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

---

### Players
For retrieving and interacting with players.

| Type                          | Function       | Arguments            |
|-------------------------------|----------------|----------------------|
| Player                        | Player:ByName  | string name          |
| Player                        | Player:ByUserId      | string id            |
| Player                        | Player:ById          | int id               |
| Player                        | Player:ByNetId       | int netId            |
| Player                        | Player:ByReferenceHub | ReferenceHub hub   |
| IReadOnlyCollection<Player>   | Player:ByRole        | RoleTypeId role      |
| IReadOnlyCollection<Player>   | Player:ByTeam        | Team team            |
| IReadOnlyCollection<Player>   | Player:ByZone        | FacilityZone zone    |
| Player                        | Player:Random        |                      |
| IReadOnlyCollection<Player> | Player:All         |                      |

---

### Round
For controlling and monitoring the game round.

| Type | Function   | Arguments |
|------|------------|-----------|
| void | Round:Lock |           |
| void | Round:Unlock |         |
| void | Round:Start |          |
| void | Round:Restart |        |
| void | Round:End  |           |

---

### SCriPt
For creating modules, commands, and registering types in SCriPt.

| Type             | Function      | Arguments                                                                                             |
|------------------|---------------|-------------------------------------------------------------------------------------------------------|
| LuaModule        | SCriPt:Module | string name                                                                  |
| LuaModule        | SCriPt:Mod           | string name                                                                    |
| LuaCustomCommand | Command       | CommandType type <br/> string name <br/> string[] aliases <br/> string description <br/> string permission <br/> Closure execute |
| void             | RegisterType  | string typeName                                                                                       |

---

### Server
For retrieving server info and sending remote/local admin commands.

| Type   | Function        | Arguments                            |
|--------|-----------------|--------------------------------------|
| string | RACommand       | string command                       |
| string | RACommandAs     | string command <br/> Player player   |
| string | LACommand       | string command                       |
| void   | SendBroadcast   | string message <br/> ushort duration |
| void   | Restart         |                                      |
| void   | Shutdown        |                                      |
