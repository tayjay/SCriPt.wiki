# SCriPt.LabAPI API Reference

_Generated on 2025-08-22 (UTC)_

## Table of Contents

- [SCriPt.LabAPI](#scriptlabapi)
    - [Config](#scriptlabapiconfig)
    - [SCriPt](#scriptlabapiscript)
    - [SCriPtLoader](#scriptlabapiscriptloader)
- [SCriPt.LabAPI.API.Lua.Globals](#scriptlabapiapiluaglobals)
    - [GlobalAdminToys](#scriptlabapiapiluaglobalsglobaladmintoys)
    - [GlobalCassie](#scriptlabapiapiluaglobalsglobalcassie)
    - [GlobalCoroutines](#scriptlabapiapiluaglobalsglobalcoroutines)
    - [GlobalData](#scriptlabapiapiluaglobalsglobaldata)
    - [GlobalDeadmanSwitch](#scriptlabapiapiluaglobalsglobaldeadmanswitch)
    - [GlobalDecon](#scriptlabapiapiluaglobalsglobaldecon)
    - [GlobalDummy](#scriptlabapiapiluaglobalsglobaldummy)
    - [GlobalEvents](#scriptlabapiapiluaglobalsglobalevents)
    - [GlobalLobby](#scriptlabapiapiluaglobalsgloballobby)
    - [GlobalNew](#scriptlabapiapiluaglobalsglobalnew)
    - [GlobalPlayers](#scriptlabapiapiluaglobalsglobalplayers)
    - [GlobalRound](#scriptlabapiapiluaglobalsglobalround)
    - [GlobalSCriPt](#scriptlabapiapiluaglobalsglobalscript)
    - [GlobalServer](#scriptlabapiapiluaglobalsglobalserver)
    - [GlobalSettings](#scriptlabapiapiluaglobalsglobalsettings)
    - [GlobalTime](#scriptlabapiapiluaglobalsglobaltime)
    - [GlobalWarhead](#scriptlabapiapiluaglobalsglobalwarhead)
- [SCriPt.LabAPI.API.Lua.Objects](#scriptlabapiapiluaobjects)
    - [LuaCustomCommand](#scriptlabapiapiluaobjectsluacustomcommand)
    - [LuaCustomData](#scriptlabapiapiluaobjectsluacustomdata)
    - [LuaCustomSettings](#scriptlabapiapiluaobjectsluacustomsettings)
    - [LuaModule](#scriptlabapiapiluaobjectsluamodule)
    - [ScriptCommandSender](#scriptlabapiapiluaobjectsluacustomcommandscriptcommandsender)
    - [ScriptHandler](#scriptlabapiapiluaobjectsscripthandler)
- [SCriPt.LabAPI.API.Lua.Proxies](#scriptlabapiapiluaproxies)
    - [ProxyAdminToy](#scriptlabapiapiluaproxiesproxyadmintoy)
    - [ProxyCapybaraToy](#scriptlabapiapiluaproxiesproxycapybaratoy)
    - [ProxyDummy](#scriptlabapiapiluaproxiesproxydummy)
    - [ProxyPlayer](#scriptlabapiapiluaproxiesproxyplayer)
- [SCriPt.LabAPI.Commands](#scriptlabapicommands)
    - [LuaCommand](#scriptlabapicommandsluacommand)
    - [LuaDisableScriptCommand](#scriptlabapicommandsluadisablescriptcommand)
    - [LuaDocsCommand](#scriptlabapicommandsluadocscommand)
    - [LuaEnableScriptCommand](#scriptlabapicommandsluaenablescriptcommand)
    - [LuaExecuteCommand](#scriptlabapicommandsluaexecutecommand)
    - [LuaListCommand](#scriptlabapicommandslualistcommand)
    - [LuaPastebinCommand](#scriptlabapicommandsluapastebincommand)
    - [LuaReloadCommand](#scriptlabapicommandsluareloadcommand)
- [SCriPt.LabAPI.Handlers](#scriptlabapihandlers)
    - [ILuaEventHandler](#scriptlabapihandlersiluaeventhandler)
    - [LuaObjectiveEvents](#scriptlabapihandlersluaobjectiveevents)
    - [LuaPlayerEvents](#scriptlabapihandlersluaplayerevents)
    - [LuaScp0492Events](#scriptlabapihandlersluascp0492events)
    - [LuaScp049Events](#scriptlabapihandlersluascp049events)
    - [LuaScp079Events](#scriptlabapihandlersluascp079events)
    - [LuaScp096Events](#scriptlabapihandlersluascp096events)
    - [LuaScp106Events](#scriptlabapihandlersluascp106events)
    - [LuaScp127Events](#scriptlabapihandlersluascp127events)
    - [LuaScp173Events](#scriptlabapihandlersluascp173events)
    - [LuaScp3114Events](#scriptlabapihandlersluascp3114events)
    - [LuaScp914Events](#scriptlabapihandlersluascp914events)
    - [LuaScp939Events](#scriptlabapihandlersluascp939events)
    - [LuaServerEvents](#scriptlabapihandlersluaserverevents)
    - [LuaWarheadEvents](#scriptlabapihandlersluawarheadevents)
    - [ScriptLoader](#scriptlabapihandlersscriptloader)
- [SCriPt.LabAPI.Utils](#scriptlabapiutils)
    - [CollectionExtensions](#scriptlabapiutilscollectionextensions)
    - [MarkdownDocGen](#scriptlabapiutilsmarkdowndocgen)

## SCriPt.LabAPI

### SCriPt.LabAPI.Config

#### SCriPt.LabAPI.Config

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `CoroutineAutoYield` | `int` | `public` | `public` |  |
| `FullAccess` | `bool` | `public` | `public` |  |


### SCriPt.LabAPI.SCriPt

#### SCriPt.LabAPI.SCriPt

- **Kind:** Class
- **Base Type:** `LabApi.Loader.Features.Plugins.Plugin<SCriPt.LabAPI.Config>`

## Fields

| Name | Type | Modifiers |
|---|---|---|
| `Scripts` | `System.Collections.Generic.Dictionary<string, SCriPt.LabAPI.API.Lua.Objects.ScriptHandler>` | `public` |

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Instance` | `SCriPt.LabAPI.SCriPt` | `public` | `private` | `yes` |
| `Author` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |
| `Name` | `string` | `public` |  |  |
| `ObjectiveEvents` | `SCriPt.LabAPI.Handlers.LuaObjectiveEvents` | `public` | `public` |  |
| `PlayerEvents` | `SCriPt.LabAPI.Handlers.LuaPlayerEvents` | `public` | `public` |  |
| `Priority` | `LabApi.Loader.Features.Plugins.Enums.LoadPriority` | `public` |  |  |
| `RequiredApiVersion` | `System.Version` | `public` |  |  |
| `Scp0492Events` | `SCriPt.LabAPI.Handlers.LuaScp0492Events` | `public` | `public` |  |
| `Scp049Events` | `SCriPt.LabAPI.Handlers.LuaScp049Events` | `public` | `public` |  |
| `Scp079Events` | `SCriPt.LabAPI.Handlers.LuaScp079Events` | `public` | `public` |  |
| `Scp096Events` | `SCriPt.LabAPI.Handlers.LuaScp096Events` | `public` | `public` |  |
| `Scp106Events` | `SCriPt.LabAPI.Handlers.LuaScp106Events` | `public` | `public` |  |
| `Scp127Events` | `SCriPt.LabAPI.Handlers.LuaScp127Events` | `public` | `public` |  |
| `Scp173Events` | `SCriPt.LabAPI.Handlers.LuaScp173Events` | `public` | `public` |  |
| `Scp3114Events` | `SCriPt.LabAPI.Handlers.LuaScp3114Events` | `public` | `public` |  |
| `Scp914Events` | `SCriPt.LabAPI.Handlers.LuaScp914Events` | `public` | `public` |  |
| `Scp939Events` | `SCriPt.LabAPI.Handlers.LuaScp939Events` | `public` | `public` |  |
| `ServerEvents` | `SCriPt.LabAPI.Handlers.LuaServerEvents` | `public` | `public` |  |
| `Version` | `System.Version` | `public` |  |  |
| `WarheadEvents` | `SCriPt.LabAPI.Handlers.LuaWarheadEvents` | `public` | `public` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `RegisterGlobal` | `RegisterGlobal<T>(string name)` | `void` | `static public` |
| `RegisterGlobal` | `RegisterGlobal(string name, System.Type type)` | `void` | `static public` |
| `RegisterType` | `RegisterType<T>()` | `void` | `static public` |
| `RegisterType` | `RegisterType(System.Type type)` | `void` | `static public` |
| `CheckForMoonSharp` | `CheckForMoonSharp()` | `bool` | `public` |
| `Disable` | `Disable()` | `void` | `public` |
| `Enable` | `Enable()` | `void` | `public` |


### SCriPt.LabAPI.SCriPtLoader

#### SCriPt.LabAPI.SCriPtLoader

- **Kind:** Class
- **Base Type:** `LabApi.Loader.Features.Plugins.Plugin`

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Author` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |
| `Name` | `string` | `public` |  |  |
| `Priority` | `LabApi.Loader.Features.Plugins.Enums.LoadPriority` | `public` |  |  |
| `RequiredApiVersion` | `System.Version` | `public` |  |  |
| `Version` | `System.Version` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Disable` | `Disable()` | `void` | `public` |
| `Enable` | `Enable()` | `void` | `public` |


## SCriPt.LabAPI.API.Lua.Globals

### SCriPt.LabAPI.API.Lua.Globals.GlobalAdminToys

#### SCriPt.LabAPI.API.Lua.Globals.GlobalAdminToys

- **Kind:** Class

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `SpawnCapybara` | `SpawnCapybara(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation = null, UnityEngine.Vector3 scale = null, bool collidable = true)` | `LabApi.Features.Wrappers.CapybaraToy` | `static public` |
| `SpawnLightSource` | `SpawnLightSource(UnityEngine.Vector3 position, float intensity = 1, System.Nullable<UnityEngine.Color> color = null, float range = 10)` | `LabApi.Features.Wrappers.LightSourceToy` | `static public` |
| `SpawnPrimitiveObject` | `SpawnPrimitiveObject(UnityEngine.PrimitiveType type, UnityEngine.Vector3 position, UnityEngine.Quaternion rotation = null, UnityEngine.Vector3 scale = null, UnityEngine.Color color = null, bool collidable = true)` | `LabApi.Features.Wrappers.PrimitiveObjectToy` | `static public` |
| `SpawnShootingTarget` | `SpawnShootingTarget(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation = null, UnityEngine.Vector3 scale = null)` | `LabApi.Features.Wrappers.ShootingTargetToy` | `static public` |
| `SpawnSpeaker` | `SpawnSpeaker(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation = null, UnityEngine.Vector3 scale = null)` | `LabApi.Features.Wrappers.SpeakerToy` | `static public` |
| `SpawnText` | `SpawnText(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation, string text)` | `LabApi.Features.Wrappers.TextToy` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalCassie

#### SCriPt.LabAPI.API.Lua.Globals.GlobalCassie

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `IsSpeaking` | `bool` | `public` |  | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `GetAllWords` | `GetAllWords()` | `string[]` | `static public` |
| `GlitchyMessage` | `GlitchyMessage(string message, float glitchChance, float jamChance)` | `void` | `static public` |
| `IsValidWord` | `IsValidWord(string word)` | `bool` | `static public` |
| `Message` | `Message(string message, bool isHeld = false, bool isNoisy = true, bool isSubtitles = false)` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalCoroutines

#### SCriPt.LabAPI.API.Lua.Globals.GlobalCoroutines

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Handles` | `System.Collections.Generic.List<MEC.CoroutineHandle>` | `public` |  |  |
| `Owner` | `SCriPt.LabAPI.API.Lua.Objects.ScriptHandler` | `public` |  |  |
| `WaitForOneFrame` | `float` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `CallContinuously` | `CallContinuously(float timeframe, MoonSharp.Interpreter.Closure closure)` | `MEC.CoroutineHandle` | `public` |
| `CallContinuously` | `CallContinuously(float timeframe, MoonSharp.Interpreter.Closure closure, object[] args)` | `MEC.CoroutineHandle` | `public` |
| `CallCoroutine` | `CallCoroutine(MoonSharp.Interpreter.Closure closure)` | `MEC.CoroutineHandle` | `public` |
| `CallCoroutine` | `CallCoroutine(MoonSharp.Interpreter.Closure closure, object[] args)` | `MEC.CoroutineHandle` | `public` |
| `CallDelayed` | `CallDelayed(float delay, MoonSharp.Interpreter.Closure closure)` | `MEC.CoroutineHandle` | `public` |
| `CallDelayed` | `CallDelayed(float delay, MoonSharp.Interpreter.Closure closure, object[] args)` | `MEC.CoroutineHandle` | `public` |
| `CallPeriodically` | `CallPeriodically(float timeframe, float period, MoonSharp.Interpreter.Closure closure)` | `MEC.CoroutineHandle` | `public` |
| `CallPeriodically` | `CallPeriodically(float timeframe, float period, MoonSharp.Interpreter.Closure closure, object[] args)` | `MEC.CoroutineHandle` | `public` |
| `Kill` | `Kill(MEC.CoroutineHandle handle)` | `void` | `public` |
| `KillAll` | `KillAll()` | `void` | `public` |
| `KillCoroutine` | `KillCoroutine(MEC.CoroutineHandle handle)` | `void` | `public` |
| `RunCoroutine` | `RunCoroutine(MoonSharp.Interpreter.Closure closure)` | `MEC.CoroutineHandle` | `public` |
| `RunCoroutine` | `RunCoroutine(MoonSharp.Interpreter.Closure closure, object[] args)` | `MEC.CoroutineHandle` | `public` |
| `WaitForSeconds` | `WaitForSeconds(float seconds)` | `float` | `public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalData

#### SCriPt.LabAPI.API.Lua.Globals.GlobalData

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `CustomData` | `System.Collections.Generic.Dictionary<string, SCriPt.LabAPI.API.Lua.Objects.LuaCustomData>` | `public` | `public` | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Get` | `Get(string name)` | `SCriPt.LabAPI.API.Lua.Objects.LuaCustomData` | `static public` |
| `LoadFromDisk` | `LoadFromDisk()` | `void` | `static public` |
| `SaveDataToDisk` | `SaveDataToDisk(string name)` | `void` | `static public` |
| `SaveDataToDisk` | `SaveDataToDisk(SCriPt.LabAPI.API.Lua.Objects.LuaCustomData data)` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalDeadmanSwitch

#### SCriPt.LabAPI.API.Lua.Globals.GlobalDeadmanSwitch

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `IsDeadmanSwitchEnabled` | `bool` | `public` | `public` | `yes` |
| `TimeLeft` | `float` | `public` | `public` | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Disable` | `Disable()` | `void` | `static public` |
| `Enable` | `Enable()` | `void` | `static public` |
| `Initiate` | `Initiate(float addDelay = 0)` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalDecon

#### SCriPt.LabAPI.API.Lua.Globals.GlobalDecon

- **Kind:** Class

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Disable` | `Disable()` | `void` | `static public` |
| `Force` | `Force()` | `void` | `static public` |
| `Reset` | `Reset()` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalDummy

#### SCriPt.LabAPI.API.Lua.Globals.GlobalDummy

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Dummies` | `System.Collections.Generic.List<LabApi.Features.Wrappers.Player>` | `public` |  |  |
| `Owner` | `SCriPt.LabAPI.API.Lua.Objects.ScriptHandler` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Action` | `Action(LabApi.Features.Wrappers.Player dummy, string action)` | `float` | `public` |
| `ActionSequence` | `ActionSequence(LabApi.Features.Wrappers.Player dummy, MoonSharp.Interpreter.Table sequence)` | `void` | `public` |
| `GetDummyActions` | `GetDummyActions(LabApi.Features.Wrappers.Player dummy)` | `MoonSharp.Interpreter.Table` | `public` |
| `Remove` | `Remove(LabApi.Features.Wrappers.Player dummy)` | `LabApi.Features.Wrappers.Player` | `public` |
| `Spawn` | `Spawn(string name)` | `LabApi.Features.Wrappers.Player` | `public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalEvents

#### SCriPt.LabAPI.API.Lua.Globals.GlobalEvents

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Doctor` | `SCriPt.LabAPI.Handlers.LuaScp049Events` | `public` |  | `yes` |
| `Dog` | `SCriPt.LabAPI.Handlers.LuaScp939Events` | `public` |  | `yes` |
| `Larry` | `SCriPt.LabAPI.Handlers.LuaScp106Events` | `public` |  | `yes` |
| `Objective` | `SCriPt.LabAPI.Handlers.LuaObjectiveEvents` | `public` |  | `yes` |
| `Peanut` | `SCriPt.LabAPI.Handlers.LuaScp173Events` | `public` |  | `yes` |
| `Player` | `SCriPt.LabAPI.Handlers.LuaPlayerEvents` | `public` |  | `yes` |
| `Scp049` | `SCriPt.LabAPI.Handlers.LuaScp049Events` | `public` |  | `yes` |
| `Scp0492` | `SCriPt.LabAPI.Handlers.LuaScp0492Events` | `public` |  | `yes` |
| `Scp079` | `SCriPt.LabAPI.Handlers.LuaScp079Events` | `public` |  | `yes` |
| `Scp096` | `SCriPt.LabAPI.Handlers.LuaScp096Events` | `public` |  | `yes` |
| `Scp106` | `SCriPt.LabAPI.Handlers.LuaScp106Events` | `public` |  | `yes` |
| `Scp127` | `SCriPt.LabAPI.Handlers.LuaScp127Events` | `public` |  | `yes` |
| `Scp173` | `SCriPt.LabAPI.Handlers.LuaScp173Events` | `public` |  | `yes` |
| `Scp3114` | `SCriPt.LabAPI.Handlers.LuaScp3114Events` | `public` |  | `yes` |
| `Scp914` | `SCriPt.LabAPI.Handlers.LuaScp914Events` | `public` |  | `yes` |
| `Scp939` | `SCriPt.LabAPI.Handlers.LuaScp939Events` | `public` |  | `yes` |
| `Server` | `SCriPt.LabAPI.Handlers.LuaServerEvents` | `public` |  | `yes` |
| `ShyGuy` | `SCriPt.LabAPI.Handlers.LuaScp096Events` | `public` |  | `yes` |
| `Skeleton` | `SCriPt.LabAPI.Handlers.LuaScp3114Events` | `public` |  | `yes` |
| `Warhead` | `SCriPt.LabAPI.Handlers.LuaWarheadEvents` | `public` |  | `yes` |
| `Zombie` | `SCriPt.LabAPI.Handlers.LuaScp0492Events` | `public` |  | `yes` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalLobby

#### SCriPt.LabAPI.API.Lua.Globals.GlobalLobby

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `IsInLobby` | `bool` | `public` |  |  |
| `IsLocked` | `bool` | `public` | `public` |  |
| `TimeLeft` | `float` | `public` | `public` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Lock` | `Lock()` | `void` | `static public` |
| `Unlock` | `Unlock()` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalNew

#### SCriPt.LabAPI.API.Lua.Globals.GlobalNew

- **Kind:** Class

## Fields

| Name | Type | Modifiers |
|---|---|---|
| `Color` | `System.Func<float, float, float, float, UnityEngine.Color>` | `static public` |
| `Quaternion` | `System.Func<float, float, float, float, UnityEngine.Quaternion>` | `static public` |
| `Vector2` | `System.Func<float, float, UnityEngine.Vector2>` | `static public` |
| `Vector3` | `System.Func<float, float, float, UnityEngine.Vector3>` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalPlayers

#### SCriPt.LabAPI.API.Lua.Globals.GlobalPlayers

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `List` | `System.Collections.Generic.IReadOnlyCollection<LabApi.Features.Wrappers.Player>` | `public` |  | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `All` | `All()` | `System.Collections.Generic.IReadOnlyCollection<LabApi.Features.Wrappers.Player>` | `static public` |
| `ById` | `ById(int id)` | `LabApi.Features.Wrappers.Player` | `static public` |
| `ByName` | `ByName(string name)` | `LabApi.Features.Wrappers.Player` | `static public` |
| `ByNetId` | `ByNetId(int netId)` | `LabApi.Features.Wrappers.Player` | `static public` |
| `ByReferenceHub` | `ByReferenceHub(ReferenceHub hub)` | `LabApi.Features.Wrappers.Player` | `static public` |
| `ByRole` | `ByRole(PlayerRoles.RoleTypeId role)` | `System.Collections.Generic.IReadOnlyCollection<LabApi.Features.Wrappers.Player>` | `static public` |
| `ByTeam` | `ByTeam(PlayerRoles.Team team)` | `System.Collections.Generic.IReadOnlyCollection<LabApi.Features.Wrappers.Player>` | `static public` |
| `ByUserId` | `ByUserId(string id)` | `LabApi.Features.Wrappers.Player` | `static public` |
| `ByZone` | `ByZone(MapGeneration.FacilityZone zone)` | `System.Collections.Generic.IReadOnlyCollection<LabApi.Features.Wrappers.Player>` | `static public` |
| `Random` | `Random()` | `LabApi.Features.Wrappers.Player` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalRound

#### SCriPt.LabAPI.API.Lua.Globals.GlobalRound

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `CanRoundEnd` | `bool` | `public` |  | `yes` |
| `InProgress` | `bool` | `public` |  | `yes` |
| `IsEnded` | `bool` | `public` |  | `yes` |
| `IsLocked` | `bool` | `public` |  | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `End` | `End()` | `void` | `static public` |
| `Lock` | `Lock()` | `void` | `static public` |
| `Restart` | `Restart()` | `void` | `static public` |
| `Start` | `Start()` | `void` | `static public` |
| `Unlock` | `Unlock()` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalSCriPt

#### SCriPt.LabAPI.API.Lua.Globals.GlobalSCriPt

- **Kind:** Class

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `AddStaticGlobal` | `AddStaticGlobal(string typeName, string globalName = null)` | `void` | `public` |
| `Command` | `Command(LabApi.Features.Enums.CommandType type, string name, string[] aliases, string description, string permission, MoonSharp.Interpreter.Closure execute)` | `SCriPt.LabAPI.API.Lua.Objects.LuaCustomCommand` | `public` |
| `Docs` | `Docs(object obj)` | `string` | `public` |
| `Global` | `Global(string name, int priority = 1)` | `SCriPt.LabAPI.API.Lua.Objects.LuaModule` | `public` |
| `Mod` | `Mod(string name, int priority = 3)` | `SCriPt.LabAPI.API.Lua.Objects.LuaModule` | `public` |
| `Module` | `Module(string name, int priority = 3)` | `SCriPt.LabAPI.API.Lua.Objects.LuaModule` | `public` |
| `RegisterType` | `RegisterType(string typeName)` | `void` | `public` |
| `Settings` | `Settings(MoonSharp.Interpreter.Table table, MoonSharp.Interpreter.Closure callback)` | `SCriPt.LabAPI.API.Lua.Objects.LuaCustomSettings` | `public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalServer

#### SCriPt.LabAPI.API.Lua.Globals.GlobalServer

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `FriendlyFire` | `bool` | `public` | `public` | `yes` |
| `IdleModeAvailable` | `bool` | `public` | `public` | `yes` |
| `IpAddress` | `string` | `public` |  | `yes` |
| `MaxPlayers` | `int` | `public` |  | `yes` |
| `Name` | `string` | `public` |  | `yes` |
| `PauseIdleMode` | `bool` | `public` | `public` | `yes` |
| `PlayerCount` | `int` | `public` |  | `yes` |
| `Port` | `int` | `public` |  | `yes` |
| `RemoteAdmins` | `System.Collections.Generic.List<LabApi.Features.Wrappers.Player>` | `public` |  | `yes` |
| `Tps` | `double` | `public` |  | `yes` |
| `IdleModeActive` | `bool` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `LACommand` | `LACommand(string command)` | `string` | `static public` |
| `RACommand` | `RACommand(string command)` | `string` | `static public` |
| `RACommandAs` | `RACommandAs(string command, LabApi.Features.Wrappers.Player player)` | `string` | `static public` |
| `Restart` | `Restart()` | `void` | `static public` |
| `SendBroadcast` | `SendBroadcast(string message, ushort duration = 5)` | `void` | `static public` |
| `Shutdown` | `Shutdown()` | `void` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalSettings

#### SCriPt.LabAPI.API.Lua.Globals.GlobalSettings

- **Kind:** Class

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Button` | `Button(string label, string buttonText, string hint = null)` | `UserSettings.ServerSpecific.SSButton` | `static public` |
| `Dropdown` | `Dropdown(string label, string[] options, int selectedIndex = 0, string hint = null)` | `UserSettings.ServerSpecific.SSDropdownSetting` | `static public` |
| `GetSettingOfPlayer` | `GetSettingOfPlayer(LabApi.Features.Wrappers.Player player, int id)` | `UserSettings.ServerSpecific.ServerSpecificSettingBase` | `static public` |
| `GroupHeader` | `GroupHeader(string label, string hint = null)` | `UserSettings.ServerSpecific.SSGroupHeader` | `static public` |
| `Keybind` | `Keybind(string label, UnityEngine.KeyCode defaultKey = None, string hint = null)` | `UserSettings.ServerSpecific.SSKeybindSetting` | `static public` |
| `Plaintext` | `Plaintext(string label, string content, string hint = null, TMPro.TMP_InputField+ContentType contentType = Standard)` | `UserSettings.ServerSpecific.SSPlaintextSetting` | `static public` |
| `RegisterTypes` | `RegisterTypes()` | `void` | `static public` |
| `Slider` | `Slider(string label, float minValue, float maxValue, float defaultValue, string hint = null)` | `UserSettings.ServerSpecific.SSSliderSetting` | `static public` |
| `TextArea` | `TextArea(string content)` | `UserSettings.ServerSpecific.SSTextArea` | `static public` |
| `TwoButtons` | `TwoButtons(string label, string buttonAText, string buttonBText, bool defaultIsB = false, string hint = null)` | `UserSettings.ServerSpecific.SSTwoButtonsSetting` | `static public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalTime

#### SCriPt.LabAPI.API.Lua.Globals.GlobalTime

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `RoundDuration` | `double` | `public` |  |  |
| `RoundTimeSpan` | `System.TimeSpan` | `public` |  |  |
| `ServerDateTimeLocal` | `System.DateTime` | `public` |  |  |
| `ServerDateTimeUtc` | `System.DateTime` | `public` |  |  |
| `ServerTimeLocal` | `long` | `public` |  |  |
| `ServerTimeUtc` | `long` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `MillisecondsToTimeSpan` | `MillisecondsToTimeSpan(long milliseconds)` | `System.TimeSpan` | `public` |
| `SecondsToTimeSpan` | `SecondsToTimeSpan(double seconds)` | `System.TimeSpan` | `public` |


### SCriPt.LabAPI.API.Lua.Globals.GlobalWarhead

#### SCriPt.LabAPI.API.Lua.Globals.GlobalWarhead

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `CooldownTime` | `double` | `public` | `public` | `yes` |
| `DetonationTime` | `float` | `public` | `public` | `yes` |
| `LeverStatus` | `bool` | `public` | `public` | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Lock` | `Lock()` | `void` | `static public` |
| `Shake` | `Shake()` | `void` | `static public` |
| `Start` | `Start()` | `void` | `static public` |
| `Stop` | `Stop()` | `void` | `static public` |
| `Unlock` | `Unlock()` | `void` | `static public` |


## SCriPt.LabAPI.API.Lua.Objects

### SCriPt.LabAPI.API.Lua.Objects.LuaCustomCommand

#### SCriPt.LabAPI.API.Lua.Objects.LuaCustomCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |
| `Register` | `Register()` | `void` | `public` |
| `Unregister` | `Unregister()` | `void` | `public` |


### SCriPt.LabAPI.API.Lua.Objects.LuaCustomData

#### SCriPt.LabAPI.API.Lua.Objects.LuaCustomData

- **Kind:** Class

## Fields

| Name | Type | Modifiers |
|---|---|---|
| `table` | `MoonSharp.Interpreter.DynValue` | `public` |

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Item` | `MoonSharp.Interpreter.DynValue` | `public` | `public` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Load` | `Load(string key)` | `MoonSharp.Interpreter.DynValue` | `public` |
| `Save` | `Save(string key, MoonSharp.Interpreter.DynValue value)` | `void` | `public` |


### SCriPt.LabAPI.API.Lua.Objects.LuaCustomSettings

#### SCriPt.LabAPI.API.Lua.Objects.LuaCustomSettings

- **Kind:** Class

## Fields

| Name | Type | Modifiers |
|---|---|---|
| `SettingsTable` | `MoonSharp.Interpreter.Table` | `public` |

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Item` | `MoonSharp.Interpreter.DynValue` | `public` | `public` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Activate` | `Activate()` | `void` | `public` |
| `Deactivate` | `Deactivate()` | `void` | `public` |


### SCriPt.LabAPI.API.Lua.Objects.LuaModule

#### SCriPt.LabAPI.API.Lua.Objects.LuaModule

- **Kind:** Class
- **Base Type:** `MoonSharp.Interpreter.Table`

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Name` | `string` | `public` |  |  |
| `Priority` | `int` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `LoadModule` | `LoadModule()` | `void` | `public` |
| `UnloadModule` | `UnloadModule()` | `void` | `public` |


### SCriPt.LabAPI.API.Lua.Objects.LuaCustomCommand.ScriptCommandSender

#### SCriPt.LabAPI.API.Lua.Objects.LuaCustomCommand+ScriptCommandSender

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Name` | `string` | `public` |  |  |
| `Player` | `LabApi.Features.Wrappers.Player` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Respond` | `Respond(string message, bool success = true)` | `void` | `public` |


### SCriPt.LabAPI.API.Lua.Objects.ScriptHandler

#### SCriPt.LabAPI.API.Lua.Objects.ScriptHandler

- **Kind:** Class
- **Base Type:** `MoonSharp.Interpreter.Script`

## Fields

| Name | Type | Modifiers |
|---|---|---|
| `Coroutines` | `SCriPt.LabAPI.API.Lua.Globals.GlobalCoroutines` | `public` |
| `CustomCommands` | `System.Collections.Generic.List<SCriPt.LabAPI.API.Lua.Objects.LuaCustomCommand>` | `public` |
| `CustomSettings` | `System.Collections.Generic.List<SCriPt.LabAPI.API.Lua.Objects.LuaCustomSettings>` | `public` |
| `Modules` | `System.Collections.Generic.List<SCriPt.LabAPI.API.Lua.Objects.LuaModule>` | `public` |

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Name` | `string` | `public` | `public` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Create` | `Create(string path, MoonSharp.Interpreter.CoreModules sandbox)` | `SCriPt.LabAPI.API.Lua.Objects.ScriptHandler` | `static public` |
| `CreateFromCommand` | `CreateFromCommand(string command, MoonSharp.Interpreter.CoreModules sandbox)` | `SCriPt.LabAPI.API.Lua.Objects.ScriptHandler` | `static public` |
| `ExecuteLoad` | `ExecuteLoad()` | `void` | `public` |
| `ExecuteUnload` | `ExecuteUnload()` | `void` | `public` |
| `SetupAPI` | `SetupAPI()` | `void` | `public` |


## SCriPt.LabAPI.API.Lua.Proxies

### SCriPt.LabAPI.API.Lua.Proxies.ProxyAdminToy

#### SCriPt.LabAPI.API.Lua.Proxies.ProxyAdminToy

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `IsStatic` | `bool` | `public` | `public` |  |
| `MovementSmoothing` | `byte` | `public` | `public` |  |
| `Position` | `UnityEngine.Vector3` | `public` | `public` |  |
| `Rotation` | `UnityEngine.Quaternion` | `public` | `public` |  |
| `Scale` | `UnityEngine.Vector3` | `public` | `public` |  |
| `SyncInterval` | `float` | `public` | `public` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Spawn` | `Spawn()` | `void` | `public` |


### SCriPt.LabAPI.API.Lua.Proxies.ProxyCapybaraToy

#### SCriPt.LabAPI.API.Lua.Proxies.ProxyCapybaraToy

- **Kind:** Class
- **Base Type:** `SCriPt.LabAPI.API.Lua.Proxies.ProxyAdminToy`

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `CollidersEnabled` | `bool` | `public` | `public` |  |


### SCriPt.LabAPI.API.Lua.Proxies.ProxyDummy

#### SCriPt.LabAPI.API.Lua.Proxies.ProxyDummy

- **Kind:** Class
- **Base Type:** `SCriPt.LabAPI.API.Lua.Proxies.ProxyPlayer`


### SCriPt.LabAPI.API.Lua.Proxies.ProxyPlayer

#### SCriPt.LabAPI.API.Lua.Proxies.ProxyPlayer

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `ArtificialHealth` | `float` | `public` | `public` |  |
| `ConnectionToClient` | `Mirror.NetworkConnectionToClient` | `public` |  |  |
| `CurrentItem` | `LabApi.Features.Wrappers.Item` | `public` | `public` |  |
| `CurrentlySpectating` | `LabApi.Features.Wrappers.Player` | `public` |  |  |
| `DisplayName` | `string` | `public` | `public` |  |
| `DoNotTrack` | `bool` | `public` |  |  |
| `Emotion` | `PlayerRoles.FirstPersonControl.Thirdperson.Subcontrollers.EmotionPresetType` | `public` | `public` |  |
| `Faction` | `PlayerRoles.Faction` | `public` |  |  |
| `Gravity` | `UnityEngine.Vector3` | `public` | `public` |  |
| `Health` | `float` | `public` | `public` |  |
| `HumeShield` | `float` | `public` | `public` |  |
| `IpAddress` | `string` | `public` |  |  |
| `IsAlive` | `bool` | `public` |  |  |
| `IsDead` | `bool` | `public` |  |  |
| `IsDummy` | `bool` | `public` |  |  |
| `IsHost` | `bool` | `public` |  |  |
| `IsHuman` | `bool` | `public` |  |  |
| `IsScp` | `bool` | `public` |  |  |
| `IsSpeaking` | `bool` | `public` |  |  |
| `LifeId` | `int` | `public` |  |  |
| `MaxArtificialHealth` | `float` | `public` | `public` |  |
| `MaxHealth` | `float` | `public` | `public` |  |
| `PlayerId` | `int` | `public` |  |  |
| `Position` | `UnityEngine.Vector3` | `public` | `public` |  |
| `Role` | `PlayerRoles.RoleTypeId` | `public` |  |  |
| `Room` | `LabApi.Features.Wrappers.Room` | `public` |  |  |
| `Rotation` | `UnityEngine.Quaternion` | `public` | `public` |  |
| `UserId` | `string` | `public` |  |  |
| `Zone` | `MapGeneration.FacilityZone` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `DisableEffect` | `DisableEffect(string effectName)` | `void` | `public` |
| `EnableEffect` | `EnableEffect(string effectName, byte intensity, float duration)` | `void` | `public` |
| `GetPermissions` | `GetPermissions()` | `string[]` | `public` |
| `Jump` | `Jump()` | `void` | `public` |
| `Jump` | `Jump(float force)` | `void` | `public` |
| `Move` | `Move(UnityEngine.Vector3 delta)` | `void` | `public` |
| `SendConsoleMessage` | `SendConsoleMessage(string message, string color = "green")` | `void` | `public` |
| `SendHint` | `SendHint(string message, float duration = 5)` | `void` | `public` |
| `SendHitMarker` | `SendHitMarker(float size = 1)` | `void` | `public` |
| `SetRole` | `SetRole(PlayerRoles.RoleTypeId newRole, PlayerRoles.RoleChangeReason reason = RemoteAdmin, PlayerRoles.RoleSpawnFlags flags = All)` | `void` | `public` |
| `Test` | `Test()` | `void` | `public` |


## SCriPt.LabAPI.Commands

### SCriPt.LabAPI.Commands.LuaCommand

#### SCriPt.LabAPI.Commands.LuaCommand

- **Kind:** Class
- **Base Type:** `ParentCommand`

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `LoadGeneratedCommands` | `LoadGeneratedCommands()` | `void` | `public` |


### SCriPt.LabAPI.Commands.LuaDisableScriptCommand

#### SCriPt.LabAPI.Commands.LuaDisableScriptCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


### SCriPt.LabAPI.Commands.LuaDocsCommand

#### SCriPt.LabAPI.Commands.LuaDocsCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `PrintTypeInfo` | `PrintTypeInfo(System.Type type, System.IO.TextWriter writer)` | `void` | `static public` |
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


### SCriPt.LabAPI.Commands.LuaEnableScriptCommand

#### SCriPt.LabAPI.Commands.LuaEnableScriptCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


### SCriPt.LabAPI.Commands.LuaExecuteCommand

#### SCriPt.LabAPI.Commands.LuaExecuteCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


### SCriPt.LabAPI.Commands.LuaListCommand

#### SCriPt.LabAPI.Commands.LuaListCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


### SCriPt.LabAPI.Commands.LuaPastebinCommand

#### SCriPt.LabAPI.Commands.LuaPastebinCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


### SCriPt.LabAPI.Commands.LuaReloadCommand

#### SCriPt.LabAPI.Commands.LuaReloadCommand

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Aliases` | `string[]` | `public` |  |  |
| `Command` | `string` | `public` |  |  |
| `Description` | `string` | `public` |  |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Execute` | `Execute(System.ArraySegment<string> arguments, CommandSystem.ICommandSender sender, out string response)` | `bool` | `public` |


## SCriPt.LabAPI.Handlers

### SCriPt.LabAPI.Handlers.ILuaEventHandler

#### SCriPt.LabAPI.Handlers.ILuaEventHandler

- **Kind:** Interface

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaObjectiveEvents

#### SCriPt.LabAPI.Handlers.LuaObjectiveEvents

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `ActivatedGeneratorCompleted` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.GeneratorActivatedObjectiveEventArgs>` |  |
| `ActivatingGeneratorCompleting` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.GeneratorActivatingObjectiveEventArgs>` |  |
| `Completed` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.ObjectiveCompletedBaseEventArgs>` |  |
| `Completing` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.ObjectiveCompletingBaseEventArgs>` |  |
| `DamagedScpCompleted` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.ScpDamagedObjectiveEventArgs>` |  |
| `DamagingScpCompleting` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.ScpDamagingObjectiveEventArgs>` |  |
| `EscapedCompleted` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.EscapedObjectiveEventArgs>` |  |
| `EscapingCompleting` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.EscapingObjectiveEventArgs>` |  |
| `KilledEnemyCompleted` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.EnemyKilledObjectiveEventArgs>` |  |
| `KillingEnemyCompleting` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.EnemyKillingObjectiveEventArgs>` |  |
| `PickedScpItemCompleted` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.ScpItemPickedObjectiveEventArgs>` |  |
| `PickingScpItemCompleting` | `System.EventHandler<LabApi.Events.Arguments.ObjectiveEvents.ScpItemPickingObjectiveEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnActivatedGenerator` | `OnActivatedGenerator(LabApi.Events.Arguments.ObjectiveEvents.GeneratorActivatedObjectiveEventArgs ev)` | `void` | `public` |
| `OnActivatingGenerator` | `OnActivatingGenerator(LabApi.Events.Arguments.ObjectiveEvents.GeneratorActivatingObjectiveEventArgs ev)` | `void` | `public` |
| `OnCompleted` | `OnCompleted(LabApi.Events.Arguments.ObjectiveEvents.ObjectiveCompletedBaseEventArgs ev)` | `void` | `public` |
| `OnCompleting` | `OnCompleting(LabApi.Events.Arguments.ObjectiveEvents.ObjectiveCompletingBaseEventArgs ev)` | `void` | `public` |
| `OnDamagedScp` | `OnDamagedScp(LabApi.Events.Arguments.ObjectiveEvents.ScpDamagedObjectiveEventArgs ev)` | `void` | `public` |
| `OnDamagingScp` | `OnDamagingScp(LabApi.Events.Arguments.ObjectiveEvents.ScpDamagingObjectiveEventArgs ev)` | `void` | `public` |
| `OnEscaped` | `OnEscaped(LabApi.Events.Arguments.ObjectiveEvents.EscapedObjectiveEventArgs ev)` | `void` | `public` |
| `OnEscaping` | `OnEscaping(LabApi.Events.Arguments.ObjectiveEvents.EscapingObjectiveEventArgs ev)` | `void` | `public` |
| `OnKilledEnemy` | `OnKilledEnemy(LabApi.Events.Arguments.ObjectiveEvents.EnemyKilledObjectiveEventArgs ev)` | `void` | `public` |
| `OnKillingEnemy` | `OnKillingEnemy(LabApi.Events.Arguments.ObjectiveEvents.EnemyKillingObjectiveEventArgs ev)` | `void` | `public` |
| `OnPickedScpItem` | `OnPickedScpItem(LabApi.Events.Arguments.ObjectiveEvents.ScpItemPickedObjectiveEventArgs ev)` | `void` | `public` |
| `OnPickingScpItem` | `OnPickingScpItem(LabApi.Events.Arguments.ObjectiveEvents.ScpItemPickingObjectiveEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaPlayerEvents

#### SCriPt.LabAPI.Handlers.LuaPlayerEvents

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `ActivatedGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerActivatedGeneratorEventArgs>` |  |
| `ActivatingGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerActivatingGeneratorEventArgs>` |  |
| `AimedWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerAimedWeaponEventArgs>` |  |
| `Banned` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerBannedEventArgs>` |  |
| `Banning` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerBanningEventArgs>` |  |
| `CancelledUsingItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerCancelledUsingItemEventArgs>` |  |
| `CancellingUsingItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerCancellingUsingItemEventArgs>` |  |
| `ChangedAttachments` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedAttachmentsEventArgs>` |  |
| `ChangedBadgeVisibility` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedBadgeVisibilityEventArgs>` |  |
| `ChangedItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedItemEventArgs>` |  |
| `ChangedNickname` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedNicknameEventArgs>` |  |
| `ChangedRadioRange` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedRadioRangeEventArgs>` |  |
| `ChangedRole` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedRoleEventArgs>` |  |
| `ChangedSpectator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangedSpectatorEventArgs>` |  |
| `ChangingAttachments` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangingAttachmentsEventArgs>` |  |
| `ChangingBadgeVisibility` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangingBadgeVisibilityEventArgs>` |  |
| `ChangingItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangingItemEventArgs>` |  |
| `ChangingNickname` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangingNicknameEventArgs>` |  |
| `ChangingRadioRange` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangingRadioRangeEventArgs>` |  |
| `ChangingRole` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerChangingRoleEventArgs>` |  |
| `ClosedGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerClosedGeneratorEventArgs>` |  |
| `ClosingGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerClosingGeneratorEventArgs>` |  |
| `Cuffed` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerCuffedEventArgs>` |  |
| `Cuffing` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerCuffingEventArgs>` |  |
| `DamagedShootingTarget` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDamagedShootingTargetEventArgs>` |  |
| `DamagedWindow` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDamagedWindowEventArgs>` |  |
| `DamagingShootingTarget` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDamagingShootingTargetEventArgs>` |  |
| `DamagingWindow` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDamagingWindowEventArgs>` |  |
| `DeactivatedGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDeactivatedGeneratorEventArgs>` |  |
| `DeactivatingGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDeactivatingGeneratorEventArgs>` |  |
| `Death` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDeathEventArgs>` |  |
| `DroppedAmmo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDroppedAmmoEventArgs>` |  |
| `DroppedItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDroppedItemEventArgs>` |  |
| `DroppingAmmo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDroppingAmmoEventArgs>` |  |
| `DroppingItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDroppingItemEventArgs>` |  |
| `DryFiredWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDryFiredWeaponEventArgs>` |  |
| `DryFiringWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDryFiringWeaponEventArgs>` |  |
| `Dying` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerDyingEventArgs>` |  |
| `EnteredHazard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEnteredHazardEventArgs>` |  |
| `EnteredPocketDimension` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEnteredPocketDimensionEventArgs>` |  |
| `EnteringHazard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEnteringHazardEventArgs>` |  |
| `EnteringPocketDimension` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEnteringPocketDimensionEventArgs>` |  |
| `Escaped` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEscapedEventArgs>` |  |
| `Escaping` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEscapingEventArgs>` |  |
| `FlippedCoin` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerFlippedCoinEventArgs>` |  |
| `FlippingCoin` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerFlippingCoinEventArgs>` |  |
| `GroupChanged` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerGroupChangedEventArgs>` |  |
| `GroupChanging` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerGroupChangingEventArgs>` |  |
| `Hurt` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerHurtEventArgs>` |  |
| `Hurting` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerHurtingEventArgs>` |  |
| `IdledTesla` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerIdledTeslaEventArgs>` |  |
| `IdlingTesla` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerIdlingTeslaEventArgs>` |  |
| `InspectedKeycard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInspectedKeycardEventArgs>` |  |
| `InspectingKeycard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInspectingKeycardEventArgs>` |  |
| `InteractedDoor` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedDoorEventArgs>` |  |
| `InteractedElevator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedElevatorEventArgs>` |  |
| `InteractedGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedGeneratorEventArgs>` |  |
| `InteractedLocker` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedLockerEventArgs>` |  |
| `InteractedScp330` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedScp330EventArgs>` |  |
| `InteractedShootingTarget` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedShootingTargetEventArgs>` |  |
| `InteractedToy` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedToyEventArgs>` |  |
| `InteractedWarheadLever` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractedWarheadLeverEventArgs>` |  |
| `InteractingDoor` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingDoorEventArgs>` |  |
| `InteractingElevator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingElevatorEventArgs>` |  |
| `InteractingGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingGeneratorEventArgs>` |  |
| `InteractingLocker` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingLockerEventArgs>` |  |
| `InteractingScp330` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingScp330EventArgs>` |  |
| `InteractingShootingTarget` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingShootingTargetEventArgs>` |  |
| `InteractingWarheadLever` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerInteractingWarheadLeverEventArgs>` |  |
| `Joined` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerJoinedEventArgs>` |  |
| `Jumped` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerJumpedEventArgs>` |  |
| `Kicked` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerKickedEventArgs>` |  |
| `Kicking` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerKickingEventArgs>` |  |
| `LeavingHazard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerLeavingHazardEventArgs>` |  |
| `LeavingPocketDimension` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerLeavingPocketDimensionEventArgs>` |  |
| `Left` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerLeftEventArgs>` |  |
| `LeftHazard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerLeftHazardEventArgs>` |  |
| `LeftPocketDimension` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerLeftPocketDimensionEventArgs>` |  |
| `MovementStateChanged` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerMovementStateChangedEventArgs>` |  |
| `Muted` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerMutedEventArgs>` |  |
| `Muting` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerMutingEventArgs>` |  |
| `OpenedGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerOpenedGeneratorEventArgs>` |  |
| `OpeningGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerOpeningGeneratorEventArgs>` |  |
| `PickedUpAmmo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpAmmoEventArgs>` |  |
| `PickedUpArmor` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpArmorEventArgs>` |  |
| `PickedUpItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpItemEventArgs>` |  |
| `PickedUpScp330` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpScp330EventArgs>` |  |
| `PickingUpAmmo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpAmmoEventArgs>` |  |
| `PickingUpArmor` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpArmorEventArgs>` |  |
| `PickingUpItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpItemEventArgs>` |  |
| `PickingUpScp330` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpScp330EventArgs>` |  |
| `PlacedBlood` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPlacedBloodEventArgs>` |  |
| `PlacedBulletHole` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPlacedBulletHoleEventArgs>` |  |
| `PlacingBlood` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPlacingBloodEventArgs>` |  |
| `PlacingBulletHole` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPlacingBulletHoleEventArgs>` |  |
| `PreAuthenticated` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPreAuthenticatedEventArgs>` |  |
| `PreAuthenticating` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerPreAuthenticatingEventArgs>` |  |
| `ProcessedJailbirdMessage` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerProcessedJailbirdMessageEventArgs>` |  |
| `ProcessingJailbirdMessage` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerProcessingJailbirdMessageEventArgs>` |  |
| `RaPlayerListAddedPlayer` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRaPlayerListAddedPlayerEventArgs>` |  |
| `RaPlayerListAddingPlayer` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRaPlayerListAddingPlayerEventArgs>` |  |
| `ReceivedAchievement` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReceivedAchievementEventArgs>` |  |
| `ReceivedLoadout` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReceivedLoadoutEventArgs>` |  |
| `ReceivingLoadout` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReceivingLoadoutEventArgs>` |  |
| `ReceivingVoiceMessage` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReceivingVoiceMessageEventArgs>` |  |
| `ReloadedWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReloadedWeaponEventArgs>` |  |
| `ReloadingWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReloadingWeaponEventArgs>` |  |
| `ReportedCheater` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReportedCheaterEventArgs>` |  |
| `ReportedPlayer` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReportedPlayerEventArgs>` |  |
| `ReportingCheater` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReportingCheaterEventArgs>` |  |
| `ReportingPlayer` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerReportingPlayerEventArgs>` |  |
| `RequestedCustomRaInfo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestedCustomRaInfoEventArgs>` |  |
| `RequestedRaPlayerInfo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestedRaPlayerInfoEventArgs>` |  |
| `RequestedRaPlayerList` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestedRaPlayerListEventArgs>` |  |
| `RequestedRaPlayersInfo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestedRaPlayersInfoEventArgs>` |  |
| `RequestingRaPlayerInfo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestingRaPlayerInfoEventArgs>` |  |
| `RequestingRaPlayerList` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestingRaPlayerListEventArgs>` |  |
| `RequestingRaPlayersInfo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRequestingRaPlayersInfoEventArgs>` |  |
| `RoomChanged` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerRoomChangedEventArgs>` |  |
| `SearchedAmmo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchedAmmoEventArgs>` |  |
| `SearchedArmor` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchedArmorEventArgs>` |  |
| `SearchedPickup` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchedPickupEventArgs>` |  |
| `SearchedToy` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchedToyEventArgs>` |  |
| `SearchingAmmo` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchingAmmoEventArgs>` |  |
| `SearchingArmor` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchingArmorEventArgs>` |  |
| `SearchingPickup` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchingPickupEventArgs>` |  |
| `SearchingToy` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchingToyEventArgs>` |  |
| `SearchToyAborted` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSearchToyAbortedEventArgs>` |  |
| `SendingAttachmentsPrefs` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSendingAttachmentsPrefsEventArgs>` |  |
| `SendingVoiceMessage` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSendingVoiceMessageEventArgs>` |  |
| `SentAttachmentsPrefs` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSentAttachmentsPrefsEventArgs>` |  |
| `ShootingWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerShootingWeaponEventArgs>` |  |
| `ShotWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerShotWeaponEventArgs>` |  |
| `Spawned` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSpawnedEventArgs>` |  |
| `SpawnedRagdoll` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSpawnedRagdollEventArgs>` |  |
| `Spawning` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSpawningEventArgs>` |  |
| `SpawningRagdoll` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSpawningRagdollEventArgs>` |  |
| `SpinnedRevolver` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSpinnedRevolverEventArgs>` |  |
| `SpinningRevolver` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerSpinningRevolverEventArgs>` |  |
| `StayingInHazard` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayersStayingInHazardEventArgs>` |  |
| `ThrewItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerThrewItemEventArgs>` |  |
| `ThrewProjectile` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerThrewProjectileEventArgs>` |  |
| `ThrowingItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerThrowingItemEventArgs>` |  |
| `ThrowingProjectile` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerThrowingProjectileEventArgs>` |  |
| `ToggledDisruptorFiringMode` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerToggledDisruptorFiringModeEventArgs>` |  |
| `ToggledFlashlight` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerToggledFlashlightEventArgs>` |  |
| `ToggledNoclip` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerToggledNoclipEventArgs>` |  |
| `ToggledRadio` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerToggledRadioEventArgs>` |  |
| `ToggledWeaponFlashlight` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerToggledWeaponFlashlightEventArgs>` |  |
| `TogglingFlashlight` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerTogglingFlashlightEventArgs>` |  |
| `TogglingNoclip` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerTogglingNoclipEventArgs>` |  |
| `TogglingRadio` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerTogglingRadioEventArgs>` |  |
| `TogglingWeaponFlashlight` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerTogglingWeaponFlashlightEventArgs>` |  |
| `TriggeredTesla` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerTriggeredTeslaEventArgs>` |  |
| `TriggeringTesla` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerTriggeringTeslaEventArgs>` |  |
| `Uncuffed` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUncuffedEventArgs>` |  |
| `Uncuffing` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUncuffingEventArgs>` |  |
| `UnloadedWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnloadedWeaponEventArgs>` |  |
| `UnloadingWeapon` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnloadingWeaponEventArgs>` |  |
| `UnlockedGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnlockedGeneratorEventArgs>` |  |
| `UnlockedWarheadButton` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnlockedWarheadButtonEventArgs>` |  |
| `UnlockingGenerator` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnlockingGeneratorEventArgs>` |  |
| `UnlockingWarheadButton` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnlockingWarheadButtonEventArgs>` |  |
| `Unmuted` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnmutedEventArgs>` |  |
| `Unmuting` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUnmutingEventArgs>` |  |
| `UpdatedEffect` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEffectUpdatedEventArgs>` |  |
| `UpdatingEffect` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerEffectUpdatingEventArgs>` |  |
| `UsedIntercom` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUsedIntercomEventArgs>` |  |
| `UsedItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUsedItemEventArgs>` |  |
| `UsedRadio` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUsedRadioEventArgs>` |  |
| `UsingIntercom` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUsingIntercomEventArgs>` |  |
| `UsingItem` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUsingItemEventArgs>` |  |
| `UsingRadio` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerUsingRadioEventArgs>` |  |
| `ValidatedVisibility` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerValidatedVisibilityEventArgs>` |  |
| `ZoneChanged` | `System.EventHandler<LabApi.Events.Arguments.PlayerEvents.PlayerZoneChangedEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnActivatedGenerator` | `OnActivatedGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerActivatedGeneratorEventArgs ev)` | `void` | `public` |
| `OnActivatingGenerator` | `OnActivatingGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerActivatingGeneratorEventArgs ev)` | `void` | `public` |
| `OnAimedWeapon` | `OnAimedWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerAimedWeaponEventArgs ev)` | `void` | `public` |
| `OnBanned` | `OnBanned(LabApi.Events.Arguments.PlayerEvents.PlayerBannedEventArgs ev)` | `void` | `public` |
| `OnBanning` | `OnBanning(LabApi.Events.Arguments.PlayerEvents.PlayerBanningEventArgs ev)` | `void` | `public` |
| `OnCancelledUsingItem` | `OnCancelledUsingItem(LabApi.Events.Arguments.PlayerEvents.PlayerCancelledUsingItemEventArgs ev)` | `void` | `public` |
| `OnCancellingUsingItem` | `OnCancellingUsingItem(LabApi.Events.Arguments.PlayerEvents.PlayerCancellingUsingItemEventArgs ev)` | `void` | `public` |
| `OnChangedAttachments` | `OnChangedAttachments(LabApi.Events.Arguments.PlayerEvents.PlayerChangedAttachmentsEventArgs ev)` | `void` | `public` |
| `OnChangedBadgeVisibility` | `OnChangedBadgeVisibility(LabApi.Events.Arguments.PlayerEvents.PlayerChangedBadgeVisibilityEventArgs ev)` | `void` | `public` |
| `OnChangedItem` | `OnChangedItem(LabApi.Events.Arguments.PlayerEvents.PlayerChangedItemEventArgs ev)` | `void` | `public` |
| `OnChangedNickname` | `OnChangedNickname(LabApi.Events.Arguments.PlayerEvents.PlayerChangedNicknameEventArgs ev)` | `void` | `public` |
| `OnChangedRadioRange` | `OnChangedRadioRange(LabApi.Events.Arguments.PlayerEvents.PlayerChangedRadioRangeEventArgs ev)` | `void` | `public` |
| `OnChangedRole` | `OnChangedRole(LabApi.Events.Arguments.PlayerEvents.PlayerChangedRoleEventArgs ev)` | `void` | `public` |
| `OnChangedSpectator` | `OnChangedSpectator(LabApi.Events.Arguments.PlayerEvents.PlayerChangedSpectatorEventArgs ev)` | `void` | `public` |
| `OnChangingAttachments` | `OnChangingAttachments(LabApi.Events.Arguments.PlayerEvents.PlayerChangingAttachmentsEventArgs ev)` | `void` | `public` |
| `OnChangingBadgeVisibility` | `OnChangingBadgeVisibility(LabApi.Events.Arguments.PlayerEvents.PlayerChangingBadgeVisibilityEventArgs ev)` | `void` | `public` |
| `OnChangingItem` | `OnChangingItem(LabApi.Events.Arguments.PlayerEvents.PlayerChangingItemEventArgs ev)` | `void` | `public` |
| `OnChangingNickname` | `OnChangingNickname(LabApi.Events.Arguments.PlayerEvents.PlayerChangingNicknameEventArgs ev)` | `void` | `public` |
| `OnChangingRadioRange` | `OnChangingRadioRange(LabApi.Events.Arguments.PlayerEvents.PlayerChangingRadioRangeEventArgs ev)` | `void` | `public` |
| `OnChangingRole` | `OnChangingRole(LabApi.Events.Arguments.PlayerEvents.PlayerChangingRoleEventArgs ev)` | `void` | `public` |
| `OnClosedGenerator` | `OnClosedGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerClosedGeneratorEventArgs ev)` | `void` | `public` |
| `OnClosingGenerator` | `OnClosingGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerClosingGeneratorEventArgs ev)` | `void` | `public` |
| `OnCuffed` | `OnCuffed(LabApi.Events.Arguments.PlayerEvents.PlayerCuffedEventArgs ev)` | `void` | `public` |
| `OnCuffing` | `OnCuffing(LabApi.Events.Arguments.PlayerEvents.PlayerCuffingEventArgs ev)` | `void` | `public` |
| `OnDamagedShootingTarget` | `OnDamagedShootingTarget(LabApi.Events.Arguments.PlayerEvents.PlayerDamagedShootingTargetEventArgs ev)` | `void` | `public` |
| `OnDamagedWindow` | `OnDamagedWindow(LabApi.Events.Arguments.PlayerEvents.PlayerDamagedWindowEventArgs ev)` | `void` | `public` |
| `OnDamagingShootingTarget` | `OnDamagingShootingTarget(LabApi.Events.Arguments.PlayerEvents.PlayerDamagingShootingTargetEventArgs ev)` | `void` | `public` |
| `OnDamagingWindow` | `OnDamagingWindow(LabApi.Events.Arguments.PlayerEvents.PlayerDamagingWindowEventArgs ev)` | `void` | `public` |
| `OnDeactivatedGenerator` | `OnDeactivatedGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerDeactivatedGeneratorEventArgs ev)` | `void` | `public` |
| `OnDeactivatingGenerator` | `OnDeactivatingGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerDeactivatingGeneratorEventArgs ev)` | `void` | `public` |
| `OnDeath` | `OnDeath(LabApi.Events.Arguments.PlayerEvents.PlayerDeathEventArgs ev)` | `void` | `public` |
| `OnDroppedAmmo` | `OnDroppedAmmo(LabApi.Events.Arguments.PlayerEvents.PlayerDroppedAmmoEventArgs ev)` | `void` | `public` |
| `OnDroppedItem` | `OnDroppedItem(LabApi.Events.Arguments.PlayerEvents.PlayerDroppedItemEventArgs ev)` | `void` | `public` |
| `OnDroppingAmmo` | `OnDroppingAmmo(LabApi.Events.Arguments.PlayerEvents.PlayerDroppingAmmoEventArgs ev)` | `void` | `public` |
| `OnDroppingItem` | `OnDroppingItem(LabApi.Events.Arguments.PlayerEvents.PlayerDroppingItemEventArgs ev)` | `void` | `public` |
| `OnDryFiredWeapon` | `OnDryFiredWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerDryFiredWeaponEventArgs ev)` | `void` | `public` |
| `OnDryFiringWeapon` | `OnDryFiringWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerDryFiringWeaponEventArgs ev)` | `void` | `public` |
| `OnDying` | `OnDying(LabApi.Events.Arguments.PlayerEvents.PlayerDyingEventArgs ev)` | `void` | `public` |
| `OnEnteredHazard` | `OnEnteredHazard(LabApi.Events.Arguments.PlayerEvents.PlayerEnteredHazardEventArgs ev)` | `void` | `public` |
| `OnEnteredPocketDimension` | `OnEnteredPocketDimension(LabApi.Events.Arguments.PlayerEvents.PlayerEnteredPocketDimensionEventArgs ev)` | `void` | `public` |
| `OnEnteringHazard` | `OnEnteringHazard(LabApi.Events.Arguments.PlayerEvents.PlayerEnteringHazardEventArgs ev)` | `void` | `public` |
| `OnEnteringPocketDimension` | `OnEnteringPocketDimension(LabApi.Events.Arguments.PlayerEvents.PlayerEnteringPocketDimensionEventArgs ev)` | `void` | `public` |
| `OnEscaped` | `OnEscaped(LabApi.Events.Arguments.PlayerEvents.PlayerEscapedEventArgs ev)` | `void` | `public` |
| `OnEscaping` | `OnEscaping(LabApi.Events.Arguments.PlayerEvents.PlayerEscapingEventArgs ev)` | `void` | `public` |
| `OnFlippedCoin` | `OnFlippedCoin(LabApi.Events.Arguments.PlayerEvents.PlayerFlippedCoinEventArgs ev)` | `void` | `public` |
| `OnFlippingCoin` | `OnFlippingCoin(LabApi.Events.Arguments.PlayerEvents.PlayerFlippingCoinEventArgs ev)` | `void` | `public` |
| `OnGroupChanged` | `OnGroupChanged(LabApi.Events.Arguments.PlayerEvents.PlayerGroupChangedEventArgs ev)` | `void` | `public` |
| `OnGroupChanging` | `OnGroupChanging(LabApi.Events.Arguments.PlayerEvents.PlayerGroupChangingEventArgs ev)` | `void` | `public` |
| `OnHurt` | `OnHurt(LabApi.Events.Arguments.PlayerEvents.PlayerHurtEventArgs ev)` | `void` | `public` |
| `OnHurting` | `OnHurting(LabApi.Events.Arguments.PlayerEvents.PlayerHurtingEventArgs ev)` | `void` | `public` |
| `OnIdledTesla` | `OnIdledTesla(LabApi.Events.Arguments.PlayerEvents.PlayerIdledTeslaEventArgs ev)` | `void` | `public` |
| `OnIdlingTesla` | `OnIdlingTesla(LabApi.Events.Arguments.PlayerEvents.PlayerIdlingTeslaEventArgs ev)` | `void` | `public` |
| `OnInspectedKeycard` | `OnInspectedKeycard(LabApi.Events.Arguments.PlayerEvents.PlayerInspectedKeycardEventArgs ev)` | `void` | `public` |
| `OnInspectingKeycard` | `OnInspectingKeycard(LabApi.Events.Arguments.PlayerEvents.PlayerInspectingKeycardEventArgs ev)` | `void` | `public` |
| `OnInteractedDoor` | `OnInteractedDoor(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedDoorEventArgs ev)` | `void` | `public` |
| `OnInteractedElevator` | `OnInteractedElevator(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedElevatorEventArgs ev)` | `void` | `public` |
| `OnInteractedGenerator` | `OnInteractedGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedGeneratorEventArgs ev)` | `void` | `public` |
| `OnInteractedLocker` | `OnInteractedLocker(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedLockerEventArgs ev)` | `void` | `public` |
| `OnInteractedScp330` | `OnInteractedScp330(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedScp330EventArgs ev)` | `void` | `public` |
| `OnInteractedShootingTarget` | `OnInteractedShootingTarget(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedShootingTargetEventArgs ev)` | `void` | `public` |
| `OnInteractedToy` | `OnInteractedToy(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedToyEventArgs ev)` | `void` | `public` |
| `OnInteractedWarheadLever` | `OnInteractedWarheadLever(LabApi.Events.Arguments.PlayerEvents.PlayerInteractedWarheadLeverEventArgs ev)` | `void` | `public` |
| `OnInteractingDoor` | `OnInteractingDoor(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingDoorEventArgs ev)` | `void` | `public` |
| `OnInteractingElevator` | `OnInteractingElevator(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingElevatorEventArgs ev)` | `void` | `public` |
| `OnInteractingGenerator` | `OnInteractingGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingGeneratorEventArgs ev)` | `void` | `public` |
| `OnInteractingLocker` | `OnInteractingLocker(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingLockerEventArgs ev)` | `void` | `public` |
| `OnInteractingScp330` | `OnInteractingScp330(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingScp330EventArgs ev)` | `void` | `public` |
| `OnInteractingShootingTarget` | `OnInteractingShootingTarget(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingShootingTargetEventArgs ev)` | `void` | `public` |
| `OnInteractingWarheadLever` | `OnInteractingWarheadLever(LabApi.Events.Arguments.PlayerEvents.PlayerInteractingWarheadLeverEventArgs ev)` | `void` | `public` |
| `OnJoined` | `OnJoined(LabApi.Events.Arguments.PlayerEvents.PlayerJoinedEventArgs ev)` | `void` | `public` |
| `OnJumped` | `OnJumped(LabApi.Events.Arguments.PlayerEvents.PlayerJumpedEventArgs ev)` | `void` | `public` |
| `OnKicked` | `OnKicked(LabApi.Events.Arguments.PlayerEvents.PlayerKickedEventArgs ev)` | `void` | `public` |
| `OnKicking` | `OnKicking(LabApi.Events.Arguments.PlayerEvents.PlayerKickingEventArgs ev)` | `void` | `public` |
| `OnLeavingHazard` | `OnLeavingHazard(LabApi.Events.Arguments.PlayerEvents.PlayerLeavingHazardEventArgs ev)` | `void` | `public` |
| `OnLeavingPocketDimension` | `OnLeavingPocketDimension(LabApi.Events.Arguments.PlayerEvents.PlayerLeavingPocketDimensionEventArgs ev)` | `void` | `public` |
| `OnLeft` | `OnLeft(LabApi.Events.Arguments.PlayerEvents.PlayerLeftEventArgs ev)` | `void` | `public` |
| `OnLeftHazard` | `OnLeftHazard(LabApi.Events.Arguments.PlayerEvents.PlayerLeftHazardEventArgs ev)` | `void` | `public` |
| `OnLeftPocketDimension` | `OnLeftPocketDimension(LabApi.Events.Arguments.PlayerEvents.PlayerLeftPocketDimensionEventArgs ev)` | `void` | `public` |
| `OnMovementStateChanged` | `OnMovementStateChanged(LabApi.Events.Arguments.PlayerEvents.PlayerMovementStateChangedEventArgs ev)` | `void` | `public` |
| `OnMuted` | `OnMuted(LabApi.Events.Arguments.PlayerEvents.PlayerMutedEventArgs ev)` | `void` | `public` |
| `OnMuting` | `OnMuting(LabApi.Events.Arguments.PlayerEvents.PlayerMutingEventArgs ev)` | `void` | `public` |
| `OnOpenedGenerator` | `OnOpenedGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerOpenedGeneratorEventArgs ev)` | `void` | `public` |
| `OnOpeningGenerator` | `OnOpeningGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerOpeningGeneratorEventArgs ev)` | `void` | `public` |
| `OnPickedUpAmmo` | `OnPickedUpAmmo(LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpAmmoEventArgs ev)` | `void` | `public` |
| `OnPickedUpArmor` | `OnPickedUpArmor(LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpArmorEventArgs ev)` | `void` | `public` |
| `OnPickedUpItem` | `OnPickedUpItem(LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpItemEventArgs ev)` | `void` | `public` |
| `OnPickedUpScp330` | `OnPickedUpScp330(LabApi.Events.Arguments.PlayerEvents.PlayerPickedUpScp330EventArgs ev)` | `void` | `public` |
| `OnPickingUpAmmo` | `OnPickingUpAmmo(LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpAmmoEventArgs ev)` | `void` | `public` |
| `OnPickingUpArmor` | `OnPickingUpArmor(LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpArmorEventArgs ev)` | `void` | `public` |
| `OnPickingUpItem` | `OnPickingUpItem(LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpItemEventArgs ev)` | `void` | `public` |
| `OnPickingUpScp330` | `OnPickingUpScp330(LabApi.Events.Arguments.PlayerEvents.PlayerPickingUpScp330EventArgs ev)` | `void` | `public` |
| `OnPlacedBlood` | `OnPlacedBlood(LabApi.Events.Arguments.PlayerEvents.PlayerPlacedBloodEventArgs ev)` | `void` | `public` |
| `OnPlacedBulletHole` | `OnPlacedBulletHole(LabApi.Events.Arguments.PlayerEvents.PlayerPlacedBulletHoleEventArgs ev)` | `void` | `public` |
| `OnPlacingBlood` | `OnPlacingBlood(LabApi.Events.Arguments.PlayerEvents.PlayerPlacingBloodEventArgs ev)` | `void` | `public` |
| `OnPlacingBulletHole` | `OnPlacingBulletHole(LabApi.Events.Arguments.PlayerEvents.PlayerPlacingBulletHoleEventArgs ev)` | `void` | `public` |
| `OnPreAuthenticated` | `OnPreAuthenticated(LabApi.Events.Arguments.PlayerEvents.PlayerPreAuthenticatedEventArgs ev)` | `void` | `public` |
| `OnPreAuthenticating` | `OnPreAuthenticating(LabApi.Events.Arguments.PlayerEvents.PlayerPreAuthenticatingEventArgs ev)` | `void` | `public` |
| `OnProcessedJailbirdMessage` | `OnProcessedJailbirdMessage(LabApi.Events.Arguments.PlayerEvents.PlayerProcessedJailbirdMessageEventArgs ev)` | `void` | `public` |
| `OnProcessingJailbirdMessage` | `OnProcessingJailbirdMessage(LabApi.Events.Arguments.PlayerEvents.PlayerProcessingJailbirdMessageEventArgs ev)` | `void` | `public` |
| `OnRaPlayerListAddedPlayer` | `OnRaPlayerListAddedPlayer(LabApi.Events.Arguments.PlayerEvents.PlayerRaPlayerListAddedPlayerEventArgs ev)` | `void` | `public` |
| `OnRaPlayerListAddingPlayer` | `OnRaPlayerListAddingPlayer(LabApi.Events.Arguments.PlayerEvents.PlayerRaPlayerListAddingPlayerEventArgs ev)` | `void` | `public` |
| `OnReceivedAchievement` | `OnReceivedAchievement(LabApi.Events.Arguments.PlayerEvents.PlayerReceivedAchievementEventArgs ev)` | `void` | `public` |
| `OnReceivedLoadout` | `OnReceivedLoadout(LabApi.Events.Arguments.PlayerEvents.PlayerReceivedLoadoutEventArgs ev)` | `void` | `public` |
| `OnReceivingLoadout` | `OnReceivingLoadout(LabApi.Events.Arguments.PlayerEvents.PlayerReceivingLoadoutEventArgs ev)` | `void` | `public` |
| `OnReceivingVoiceMessage` | `OnReceivingVoiceMessage(LabApi.Events.Arguments.PlayerEvents.PlayerReceivingVoiceMessageEventArgs ev)` | `void` | `public` |
| `OnReloadedWeapon` | `OnReloadedWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerReloadedWeaponEventArgs ev)` | `void` | `public` |
| `OnReloadingWeapon` | `OnReloadingWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerReloadingWeaponEventArgs ev)` | `void` | `public` |
| `OnReportedCheater` | `OnReportedCheater(LabApi.Events.Arguments.PlayerEvents.PlayerReportedCheaterEventArgs ev)` | `void` | `public` |
| `OnReportedPlayer` | `OnReportedPlayer(LabApi.Events.Arguments.PlayerEvents.PlayerReportedPlayerEventArgs ev)` | `void` | `public` |
| `OnReportingCheater` | `OnReportingCheater(LabApi.Events.Arguments.PlayerEvents.PlayerReportingCheaterEventArgs ev)` | `void` | `public` |
| `OnReportingPlayer` | `OnReportingPlayer(LabApi.Events.Arguments.PlayerEvents.PlayerReportingPlayerEventArgs ev)` | `void` | `public` |
| `OnRequestedCustomRaInfo` | `OnRequestedCustomRaInfo(LabApi.Events.Arguments.PlayerEvents.PlayerRequestedCustomRaInfoEventArgs ev)` | `void` | `public` |
| `OnRequestedRaPlayerInfo` | `OnRequestedRaPlayerInfo(LabApi.Events.Arguments.PlayerEvents.PlayerRequestedRaPlayerInfoEventArgs ev)` | `void` | `public` |
| `OnRequestedRaPlayerList` | `OnRequestedRaPlayerList(LabApi.Events.Arguments.PlayerEvents.PlayerRequestedRaPlayerListEventArgs ev)` | `void` | `public` |
| `OnRequestedRaPlayersInfo` | `OnRequestedRaPlayersInfo(LabApi.Events.Arguments.PlayerEvents.PlayerRequestedRaPlayersInfoEventArgs ev)` | `void` | `public` |
| `OnRequestingRaPlayerInfo` | `OnRequestingRaPlayerInfo(LabApi.Events.Arguments.PlayerEvents.PlayerRequestingRaPlayerInfoEventArgs ev)` | `void` | `public` |
| `OnRequestingRaPlayerList` | `OnRequestingRaPlayerList(LabApi.Events.Arguments.PlayerEvents.PlayerRequestingRaPlayerListEventArgs ev)` | `void` | `public` |
| `OnRequestingRaPlayersInfo` | `OnRequestingRaPlayersInfo(LabApi.Events.Arguments.PlayerEvents.PlayerRequestingRaPlayersInfoEventArgs ev)` | `void` | `public` |
| `OnRoomChanged` | `OnRoomChanged(LabApi.Events.Arguments.PlayerEvents.PlayerRoomChangedEventArgs ev)` | `void` | `public` |
| `OnSearchedAmmo` | `OnSearchedAmmo(LabApi.Events.Arguments.PlayerEvents.PlayerSearchedAmmoEventArgs ev)` | `void` | `public` |
| `OnSearchedArmor` | `OnSearchedArmor(LabApi.Events.Arguments.PlayerEvents.PlayerSearchedArmorEventArgs ev)` | `void` | `public` |
| `OnSearchedPickup` | `OnSearchedPickup(LabApi.Events.Arguments.PlayerEvents.PlayerSearchedPickupEventArgs ev)` | `void` | `public` |
| `OnSearchedToy` | `OnSearchedToy(LabApi.Events.Arguments.PlayerEvents.PlayerSearchedToyEventArgs ev)` | `void` | `public` |
| `OnSearchingAmmo` | `OnSearchingAmmo(LabApi.Events.Arguments.PlayerEvents.PlayerSearchingAmmoEventArgs ev)` | `void` | `public` |
| `OnSearchingArmor` | `OnSearchingArmor(LabApi.Events.Arguments.PlayerEvents.PlayerSearchingArmorEventArgs ev)` | `void` | `public` |
| `OnSearchingPickup` | `OnSearchingPickup(LabApi.Events.Arguments.PlayerEvents.PlayerSearchingPickupEventArgs ev)` | `void` | `public` |
| `OnSearchingToy` | `OnSearchingToy(LabApi.Events.Arguments.PlayerEvents.PlayerSearchingToyEventArgs ev)` | `void` | `public` |
| `OnSearchToyAborted` | `OnSearchToyAborted(LabApi.Events.Arguments.PlayerEvents.PlayerSearchToyAbortedEventArgs ev)` | `void` | `public` |
| `OnSendingAttachmentsPrefs` | `OnSendingAttachmentsPrefs(LabApi.Events.Arguments.PlayerEvents.PlayerSendingAttachmentsPrefsEventArgs ev)` | `void` | `public` |
| `OnSendingVoiceMessage` | `OnSendingVoiceMessage(LabApi.Events.Arguments.PlayerEvents.PlayerSendingVoiceMessageEventArgs ev)` | `void` | `public` |
| `OnSentAttachmentsPrefs` | `OnSentAttachmentsPrefs(LabApi.Events.Arguments.PlayerEvents.PlayerSentAttachmentsPrefsEventArgs ev)` | `void` | `public` |
| `OnShootingWeapon` | `OnShootingWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerShootingWeaponEventArgs ev)` | `void` | `public` |
| `OnShotWeapon` | `OnShotWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerShotWeaponEventArgs ev)` | `void` | `public` |
| `OnSpawned` | `OnSpawned(LabApi.Events.Arguments.PlayerEvents.PlayerSpawnedEventArgs ev)` | `void` | `public` |
| `OnSpawnedRagdoll` | `OnSpawnedRagdoll(LabApi.Events.Arguments.PlayerEvents.PlayerSpawnedRagdollEventArgs ev)` | `void` | `public` |
| `OnSpawning` | `OnSpawning(LabApi.Events.Arguments.PlayerEvents.PlayerSpawningEventArgs ev)` | `void` | `public` |
| `OnSpawningRagdoll` | `OnSpawningRagdoll(LabApi.Events.Arguments.PlayerEvents.PlayerSpawningRagdollEventArgs ev)` | `void` | `public` |
| `OnSpinnedRevolver` | `OnSpinnedRevolver(LabApi.Events.Arguments.PlayerEvents.PlayerSpinnedRevolverEventArgs ev)` | `void` | `public` |
| `OnSpinningRevolver` | `OnSpinningRevolver(LabApi.Events.Arguments.PlayerEvents.PlayerSpinningRevolverEventArgs ev)` | `void` | `public` |
| `OnStayingInHazard` | `OnStayingInHazard(LabApi.Events.Arguments.PlayerEvents.PlayersStayingInHazardEventArgs ev)` | `void` | `public` |
| `OnThrewItem` | `OnThrewItem(LabApi.Events.Arguments.PlayerEvents.PlayerThrewItemEventArgs ev)` | `void` | `public` |
| `OnThrewProjectile` | `OnThrewProjectile(LabApi.Events.Arguments.PlayerEvents.PlayerThrewProjectileEventArgs ev)` | `void` | `public` |
| `OnThrowingItem` | `OnThrowingItem(LabApi.Events.Arguments.PlayerEvents.PlayerThrowingItemEventArgs ev)` | `void` | `public` |
| `OnThrowingProjectile` | `OnThrowingProjectile(LabApi.Events.Arguments.PlayerEvents.PlayerThrowingProjectileEventArgs ev)` | `void` | `public` |
| `OnToggledDisruptorFiringMode` | `OnToggledDisruptorFiringMode(LabApi.Events.Arguments.PlayerEvents.PlayerToggledDisruptorFiringModeEventArgs ev)` | `void` | `public` |
| `OnToggledFlashlight` | `OnToggledFlashlight(LabApi.Events.Arguments.PlayerEvents.PlayerToggledFlashlightEventArgs ev)` | `void` | `public` |
| `OnToggledNoclip` | `OnToggledNoclip(LabApi.Events.Arguments.PlayerEvents.PlayerToggledNoclipEventArgs ev)` | `void` | `public` |
| `OnToggledRadio` | `OnToggledRadio(LabApi.Events.Arguments.PlayerEvents.PlayerToggledRadioEventArgs ev)` | `void` | `public` |
| `OnToggledWeaponFlashlight` | `OnToggledWeaponFlashlight(LabApi.Events.Arguments.PlayerEvents.PlayerToggledWeaponFlashlightEventArgs ev)` | `void` | `public` |
| `OnTogglingFlashlight` | `OnTogglingFlashlight(LabApi.Events.Arguments.PlayerEvents.PlayerTogglingFlashlightEventArgs ev)` | `void` | `public` |
| `OnTogglingNoclip` | `OnTogglingNoclip(LabApi.Events.Arguments.PlayerEvents.PlayerTogglingNoclipEventArgs ev)` | `void` | `public` |
| `OnTogglingRadio` | `OnTogglingRadio(LabApi.Events.Arguments.PlayerEvents.PlayerTogglingRadioEventArgs ev)` | `void` | `public` |
| `OnTogglingWeaponFlashlight` | `OnTogglingWeaponFlashlight(LabApi.Events.Arguments.PlayerEvents.PlayerTogglingWeaponFlashlightEventArgs ev)` | `void` | `public` |
| `OnTriggeredTesla` | `OnTriggeredTesla(LabApi.Events.Arguments.PlayerEvents.PlayerTriggeredTeslaEventArgs ev)` | `void` | `public` |
| `OnTriggeringTesla` | `OnTriggeringTesla(LabApi.Events.Arguments.PlayerEvents.PlayerTriggeringTeslaEventArgs ev)` | `void` | `public` |
| `OnUncuffed` | `OnUncuffed(LabApi.Events.Arguments.PlayerEvents.PlayerUncuffedEventArgs ev)` | `void` | `public` |
| `OnUncuffing` | `OnUncuffing(LabApi.Events.Arguments.PlayerEvents.PlayerUncuffingEventArgs ev)` | `void` | `public` |
| `OnUnloadedWeapon` | `OnUnloadedWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerUnloadedWeaponEventArgs ev)` | `void` | `public` |
| `OnUnloadingWeapon` | `OnUnloadingWeapon(LabApi.Events.Arguments.PlayerEvents.PlayerUnloadingWeaponEventArgs ev)` | `void` | `public` |
| `OnUnlockedGenerator` | `OnUnlockedGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerUnlockedGeneratorEventArgs ev)` | `void` | `public` |
| `OnUnlockedWarheadButton` | `OnUnlockedWarheadButton(LabApi.Events.Arguments.PlayerEvents.PlayerUnlockedWarheadButtonEventArgs ev)` | `void` | `public` |
| `OnUnlockingGenerator` | `OnUnlockingGenerator(LabApi.Events.Arguments.PlayerEvents.PlayerUnlockingGeneratorEventArgs ev)` | `void` | `public` |
| `OnUnlockingWarheadButton` | `OnUnlockingWarheadButton(LabApi.Events.Arguments.PlayerEvents.PlayerUnlockingWarheadButtonEventArgs ev)` | `void` | `public` |
| `OnUnmuted` | `OnUnmuted(LabApi.Events.Arguments.PlayerEvents.PlayerUnmutedEventArgs ev)` | `void` | `public` |
| `OnUnmuting` | `OnUnmuting(LabApi.Events.Arguments.PlayerEvents.PlayerUnmutingEventArgs ev)` | `void` | `public` |
| `OnUpdatedEffect` | `OnUpdatedEffect(LabApi.Events.Arguments.PlayerEvents.PlayerEffectUpdatedEventArgs ev)` | `void` | `public` |
| `OnUpdatingEffect` | `OnUpdatingEffect(LabApi.Events.Arguments.PlayerEvents.PlayerEffectUpdatingEventArgs ev)` | `void` | `public` |
| `OnUsedIntercom` | `OnUsedIntercom(LabApi.Events.Arguments.PlayerEvents.PlayerUsedIntercomEventArgs ev)` | `void` | `public` |
| `OnUsedItem` | `OnUsedItem(LabApi.Events.Arguments.PlayerEvents.PlayerUsedItemEventArgs ev)` | `void` | `public` |
| `OnUsedRadio` | `OnUsedRadio(LabApi.Events.Arguments.PlayerEvents.PlayerUsedRadioEventArgs ev)` | `void` | `public` |
| `OnUsingIntercom` | `OnUsingIntercom(LabApi.Events.Arguments.PlayerEvents.PlayerUsingIntercomEventArgs ev)` | `void` | `public` |
| `OnUsingItem` | `OnUsingItem(LabApi.Events.Arguments.PlayerEvents.PlayerUsingItemEventArgs ev)` | `void` | `public` |
| `OnUsingRadio` | `OnUsingRadio(LabApi.Events.Arguments.PlayerEvents.PlayerUsingRadioEventArgs ev)` | `void` | `public` |
| `OnValidatedVisibility` | `OnValidatedVisibility(LabApi.Events.Arguments.PlayerEvents.PlayerValidatedVisibilityEventArgs ev)` | `void` | `public` |
| `OnZoneChanged` | `OnZoneChanged(LabApi.Events.Arguments.PlayerEvents.PlayerZoneChangedEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp0492Events

#### SCriPt.LabAPI.Handlers.LuaScp0492Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `ConsumedCorpse` | `System.EventHandler<LabApi.Events.Arguments.Scp0492Events.Scp0492ConsumedCorpseEventArgs>` |  |
| `ConsumingCorpse` | `System.EventHandler<LabApi.Events.Arguments.Scp0492Events.Scp0492ConsumingCorpseEventArgs>` |  |
| `StartedConsumingCorpse` | `System.EventHandler<LabApi.Events.Arguments.Scp0492Events.Scp0492StartedConsumingCorpseEventArgs>` |  |
| `StartingConsumingCorpse` | `System.EventHandler<LabApi.Events.Arguments.Scp0492Events.Scp0492StartingConsumingCorpseEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnConsumedCorpse` | `OnConsumedCorpse(LabApi.Events.Arguments.Scp0492Events.Scp0492ConsumedCorpseEventArgs ev)` | `void` | `public` |
| `OnConsumingCorpse` | `OnConsumingCorpse(LabApi.Events.Arguments.Scp0492Events.Scp0492ConsumingCorpseEventArgs ev)` | `void` | `public` |
| `OnStartedConsumingCorpse` | `OnStartedConsumingCorpse(LabApi.Events.Arguments.Scp0492Events.Scp0492StartedConsumingCorpseEventArgs ev)` | `void` | `public` |
| `OnStartingConsumingCorpse` | `OnStartingConsumingCorpse(LabApi.Events.Arguments.Scp0492Events.Scp0492StartingConsumingCorpseEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp049Events

#### SCriPt.LabAPI.Handlers.LuaScp049Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `ResurrectedBody` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049ResurrectedBodyEventArgs>` |  |
| `ResurrectingBody` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049ResurrectingBodyEventArgs>` |  |
| `StartingResurrection` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049StartingResurrectionEventArgs>` |  |
| `UsedDoctorsCall` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049UsedDoctorsCallEventArgs>` |  |
| `UsedSense` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049UsedSenseEventArgs>` |  |
| `UsingDoctorsCall` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049UsingDoctorsCallEventArgs>` |  |
| `UsingSense` | `System.EventHandler<LabApi.Events.Arguments.Scp049Events.Scp049UsingSenseEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnResurrectedBody` | `OnResurrectedBody(LabApi.Events.Arguments.Scp049Events.Scp049ResurrectedBodyEventArgs ev)` | `void` | `public` |
| `OnResurrectingBody` | `OnResurrectingBody(LabApi.Events.Arguments.Scp049Events.Scp049ResurrectingBodyEventArgs ev)` | `void` | `public` |
| `OnStartingResurrection` | `OnStartingResurrection(LabApi.Events.Arguments.Scp049Events.Scp049StartingResurrectionEventArgs ev)` | `void` | `public` |
| `OnUsedDoctorsCall` | `OnUsedDoctorsCall(LabApi.Events.Arguments.Scp049Events.Scp049UsedDoctorsCallEventArgs ev)` | `void` | `public` |
| `OnUsedSense` | `OnUsedSense(LabApi.Events.Arguments.Scp049Events.Scp049UsedSenseEventArgs ev)` | `void` | `public` |
| `OnUsingDoctorsCall` | `OnUsingDoctorsCall(LabApi.Events.Arguments.Scp049Events.Scp049UsingDoctorsCallEventArgs ev)` | `void` | `public` |
| `OnUsingSense` | `OnUsingSense(LabApi.Events.Arguments.Scp049Events.Scp049UsingSenseEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp079Events

#### SCriPt.LabAPI.Handlers.LuaScp079Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `BlackedOutRoom` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079BlackedOutRoomEventArgs>` |  |
| `BlackedOutZone` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079BlackedOutZoneEventArgs>` |  |
| `BlackingOutRoom` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079BlackingOutRoomEventsArgs>` |  |
| `BlackingOutZone` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079BlackingOutZoneEventArgs>` |  |
| `CancelledRoomLockdown` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079CancelledRoomLockdownEventArgs>` |  |
| `CancellingRoomLockdown` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079CancellingRoomLockdownEventArgs>` |  |
| `ChangedCamera` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079ChangedCameraEventArgs>` |  |
| `ChangingCamera` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079ChangingCameraEventArgs>` |  |
| `GainedExperience` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079GainedExperienceEventArgs>` |  |
| `GainingExperience` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079GainingExperienceEventArgs>` |  |
| `LeveledUp` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079LeveledUpEventArgs>` |  |
| `LevelingUp` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079LevelingUpEventArgs>` |  |
| `LockedDoor` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079LockedDoorEventArgs>` |  |
| `LockedDownRoom` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079LockedDownRoomEventArgs>` |  |
| `LockingDoor` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079LockingDoorEventArgs>` |  |
| `LockingDownRoom` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079LockingDownRoomEventArgs>` |  |
| `Pinged` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079PingedEventArgs>` |  |
| `Pinging` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079PingingEventArgs>` |  |
| `Recontained` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079RecontainedEventArgs>` |  |
| `Recontaining` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079RecontainingEventArgs>` |  |
| `UnlockedDoor` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079UnlockedDoorEventArgs>` |  |
| `UnlockingDoor` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079UnlockingDoorEventArgs>` |  |
| `UsedTesla` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079UsedTeslaEventArgs>` |  |
| `UsingTesla` | `System.EventHandler<LabApi.Events.Arguments.Scp079Events.Scp079UsingTeslaEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnBlackedOutRoom` | `OnBlackedOutRoom(LabApi.Events.Arguments.Scp079Events.Scp079BlackedOutRoomEventArgs ev)` | `void` | `public` |
| `OnBlackedOutZone` | `OnBlackedOutZone(LabApi.Events.Arguments.Scp079Events.Scp079BlackedOutZoneEventArgs ev)` | `void` | `public` |
| `OnBlackingOutRoom` | `OnBlackingOutRoom(LabApi.Events.Arguments.Scp079Events.Scp079BlackingOutRoomEventsArgs ev)` | `void` | `public` |
| `OnBlackingOutZone` | `OnBlackingOutZone(LabApi.Events.Arguments.Scp079Events.Scp079BlackingOutZoneEventArgs ev)` | `void` | `public` |
| `OnCancelledRoomLockdown` | `OnCancelledRoomLockdown(LabApi.Events.Arguments.Scp079Events.Scp079CancelledRoomLockdownEventArgs ev)` | `void` | `public` |
| `OnCancellingRoomLockdown` | `OnCancellingRoomLockdown(LabApi.Events.Arguments.Scp079Events.Scp079CancellingRoomLockdownEventArgs ev)` | `void` | `public` |
| `OnChangedCamera` | `OnChangedCamera(LabApi.Events.Arguments.Scp079Events.Scp079ChangedCameraEventArgs ev)` | `void` | `public` |
| `OnChangingCamera` | `OnChangingCamera(LabApi.Events.Arguments.Scp079Events.Scp079ChangingCameraEventArgs ev)` | `void` | `public` |
| `OnGainedExperience` | `OnGainedExperience(LabApi.Events.Arguments.Scp079Events.Scp079GainedExperienceEventArgs ev)` | `void` | `public` |
| `OnGainingExperience` | `OnGainingExperience(LabApi.Events.Arguments.Scp079Events.Scp079GainingExperienceEventArgs ev)` | `void` | `public` |
| `OnLeveledUp` | `OnLeveledUp(LabApi.Events.Arguments.Scp079Events.Scp079LeveledUpEventArgs ev)` | `void` | `public` |
| `OnLevelingUp` | `OnLevelingUp(LabApi.Events.Arguments.Scp079Events.Scp079LevelingUpEventArgs ev)` | `void` | `public` |
| `OnLockedDoor` | `OnLockedDoor(LabApi.Events.Arguments.Scp079Events.Scp079LockedDoorEventArgs ev)` | `void` | `public` |
| `OnLockedDownRoom` | `OnLockedDownRoom(LabApi.Events.Arguments.Scp079Events.Scp079LockedDownRoomEventArgs ev)` | `void` | `public` |
| `OnLockingDoor` | `OnLockingDoor(LabApi.Events.Arguments.Scp079Events.Scp079LockingDoorEventArgs ev)` | `void` | `public` |
| `OnLockingDownRoom` | `OnLockingDownRoom(LabApi.Events.Arguments.Scp079Events.Scp079LockingDownRoomEventArgs ev)` | `void` | `public` |
| `OnPinged` | `OnPinged(LabApi.Events.Arguments.Scp079Events.Scp079PingedEventArgs ev)` | `void` | `public` |
| `OnPinging` | `OnPinging(LabApi.Events.Arguments.Scp079Events.Scp079PingingEventArgs ev)` | `void` | `public` |
| `OnRecontained` | `OnRecontained(LabApi.Events.Arguments.Scp079Events.Scp079RecontainedEventArgs ev)` | `void` | `public` |
| `OnRecontaining` | `OnRecontaining(LabApi.Events.Arguments.Scp079Events.Scp079RecontainingEventArgs ev)` | `void` | `public` |
| `OnUnlockedDoor` | `OnUnlockedDoor(LabApi.Events.Arguments.Scp079Events.Scp079UnlockedDoorEventArgs ev)` | `void` | `public` |
| `OnUnlockingDoor` | `OnUnlockingDoor(LabApi.Events.Arguments.Scp079Events.Scp079UnlockingDoorEventArgs ev)` | `void` | `public` |
| `OnUsedTesla` | `OnUsedTesla(LabApi.Events.Arguments.Scp079Events.Scp079UsedTeslaEventArgs ev)` | `void` | `public` |
| `OnUsingTesla` | `OnUsingTesla(LabApi.Events.Arguments.Scp079Events.Scp079UsingTeslaEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp096Events

#### SCriPt.LabAPI.Handlers.LuaScp096Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `AddedTarget` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096AddedTargetEventArgs>` |  |
| `AddingTarget` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096AddingTargetEventArgs>` |  |
| `ChangedState` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096ChangedStateEventArgs>` |  |
| `ChangingState` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096ChangingStateEventArgs>` |  |
| `Charged` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096ChargedEventArgs>` |  |
| `Charging` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096ChargingEventArgs>` |  |
| `Enraged` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096EnragedEventArgs>` |  |
| `Enraging` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096EnragingEventArgs>` |  |
| `PriedGate` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096PriedGateEventArgs>` |  |
| `PryingGate` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096PryingGateEventArgs>` |  |
| `StartCrying` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096StartCryingEventArgs>` |  |
| `StartedCrying` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096StartedCryingEventArgs>` |  |
| `TriedNotToCry` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096TriedNotToCryEventArgs>` |  |
| `TryingNotToCry` | `System.EventHandler<LabApi.Events.Arguments.Scp096Events.Scp096TryingNotToCryEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnAddedTarget` | `OnAddedTarget(LabApi.Events.Arguments.Scp096Events.Scp096AddedTargetEventArgs ev)` | `void` | `public` |
| `OnAddingTarget` | `OnAddingTarget(LabApi.Events.Arguments.Scp096Events.Scp096AddingTargetEventArgs ev)` | `void` | `public` |
| `OnChangedState` | `OnChangedState(LabApi.Events.Arguments.Scp096Events.Scp096ChangedStateEventArgs ev)` | `void` | `public` |
| `OnChangingState` | `OnChangingState(LabApi.Events.Arguments.Scp096Events.Scp096ChangingStateEventArgs ev)` | `void` | `public` |
| `OnCharged` | `OnCharged(LabApi.Events.Arguments.Scp096Events.Scp096ChargedEventArgs ev)` | `void` | `public` |
| `OnCharging` | `OnCharging(LabApi.Events.Arguments.Scp096Events.Scp096ChargingEventArgs ev)` | `void` | `public` |
| `OnEnraged` | `OnEnraged(LabApi.Events.Arguments.Scp096Events.Scp096EnragedEventArgs ev)` | `void` | `public` |
| `OnEnraging` | `OnEnraging(LabApi.Events.Arguments.Scp096Events.Scp096EnragingEventArgs ev)` | `void` | `public` |
| `OnPriedGate` | `OnPriedGate(LabApi.Events.Arguments.Scp096Events.Scp096PriedGateEventArgs ev)` | `void` | `public` |
| `OnPryingGate` | `OnPryingGate(LabApi.Events.Arguments.Scp096Events.Scp096PryingGateEventArgs ev)` | `void` | `public` |
| `OnStartCrying` | `OnStartCrying(LabApi.Events.Arguments.Scp096Events.Scp096StartCryingEventArgs ev)` | `void` | `public` |
| `OnStartedCrying` | `OnStartedCrying(LabApi.Events.Arguments.Scp096Events.Scp096StartedCryingEventArgs ev)` | `void` | `public` |
| `OnTriedNotToCry` | `OnTriedNotToCry(LabApi.Events.Arguments.Scp096Events.Scp096TriedNotToCryEventArgs ev)` | `void` | `public` |
| `OnTryingNotToCry` | `OnTryingNotToCry(LabApi.Events.Arguments.Scp096Events.Scp096TryingNotToCryEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp106Events

#### SCriPt.LabAPI.Handlers.LuaScp106Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `ChangedStalkMode` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106ChangedStalkModeEventArgs>` |  |
| `ChangedSubmersionStatus` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106ChangedSubmersionStatusEventArgs>` |  |
| `ChangedVigor` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106ChangedVigorEventArgs>` |  |
| `ChangingStalkMode` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106ChangingStalkModeEventArgs>` |  |
| `ChangingSubmersionStatus` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106ChangingSubmersionStatusEventArgs>` |  |
| `ChangingVigor` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106ChangingVigorEventArgs>` |  |
| `TeleportedPlayer` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106TeleportedPlayerEvent>` |  |
| `TeleportingPlayer` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106TeleportingPlayerEvent>` |  |
| `UsedHunterAtlas` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106UsedHunterAtlasEventArgs>` |  |
| `UsingHunterAtlas` | `System.EventHandler<LabApi.Events.Arguments.Scp106Events.Scp106UsingHunterAtlasEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnChangedStalkMode` | `OnChangedStalkMode(LabApi.Events.Arguments.Scp106Events.Scp106ChangedStalkModeEventArgs ev)` | `void` | `public` |
| `OnChangedSubmersionStatus` | `OnChangedSubmersionStatus(LabApi.Events.Arguments.Scp106Events.Scp106ChangedSubmersionStatusEventArgs ev)` | `void` | `public` |
| `OnChangedVigor` | `OnChangedVigor(LabApi.Events.Arguments.Scp106Events.Scp106ChangedVigorEventArgs ev)` | `void` | `public` |
| `OnChangingStalkMode` | `OnChangingStalkMode(LabApi.Events.Arguments.Scp106Events.Scp106ChangingStalkModeEventArgs ev)` | `void` | `public` |
| `OnChangingSubmersionStatus` | `OnChangingSubmersionStatus(LabApi.Events.Arguments.Scp106Events.Scp106ChangingSubmersionStatusEventArgs ev)` | `void` | `public` |
| `OnChangingVigor` | `OnChangingVigor(LabApi.Events.Arguments.Scp106Events.Scp106ChangingVigorEventArgs ev)` | `void` | `public` |
| `OnTeleportedPlayer` | `OnTeleportedPlayer(LabApi.Events.Arguments.Scp106Events.Scp106TeleportedPlayerEvent ev)` | `void` | `public` |
| `OnTeleportingPlayer` | `OnTeleportingPlayer(LabApi.Events.Arguments.Scp106Events.Scp106TeleportingPlayerEvent ev)` | `void` | `public` |
| `OnUsedHunterAtlas` | `OnUsedHunterAtlas(LabApi.Events.Arguments.Scp106Events.Scp106UsedHunterAtlasEventArgs ev)` | `void` | `public` |
| `OnUsingHunterAtlas` | `OnUsingHunterAtlas(LabApi.Events.Arguments.Scp106Events.Scp106UsingHunterAtlasEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp127Events

#### SCriPt.LabAPI.Handlers.LuaScp127Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `GainedExperience` | `System.EventHandler<LabApi.Events.Arguments.Scp127Events.Scp127GainExperienceEventArgs>` |  |
| `GainingExperience` | `System.EventHandler<LabApi.Events.Arguments.Scp127Events.Scp127GainingExperienceEventArgs>` |  |
| `LeveledUp` | `System.EventHandler<LabApi.Events.Arguments.Scp127Events.Scp127LevelUpEventArgs>` |  |
| `LevellingUp` | `System.EventHandler<LabApi.Events.Arguments.Scp127Events.Scp127LevellingUpEventArgs>` |  |
| `Talked` | `System.EventHandler<LabApi.Events.Arguments.Scp127Events.Scp127TalkedEventArgs>` |  |
| `Talking` | `System.EventHandler<LabApi.Events.Arguments.Scp127Events.Scp127TalkingEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnGainedExperience` | `OnGainedExperience(LabApi.Events.Arguments.Scp127Events.Scp127GainExperienceEventArgs ev)` | `void` | `public` |
| `OnGainingExperience` | `OnGainingExperience(LabApi.Events.Arguments.Scp127Events.Scp127GainingExperienceEventArgs ev)` | `void` | `public` |
| `OnLeveledUp` | `OnLeveledUp(LabApi.Events.Arguments.Scp127Events.Scp127LevelUpEventArgs ev)` | `void` | `public` |
| `OnLevellingUp` | `OnLevellingUp(LabApi.Events.Arguments.Scp127Events.Scp127LevellingUpEventArgs ev)` | `void` | `public` |
| `OnTalked` | `OnTalked(LabApi.Events.Arguments.Scp127Events.Scp127TalkedEventArgs ev)` | `void` | `public` |
| `OnTalking` | `OnTalking(LabApi.Events.Arguments.Scp127Events.Scp127TalkingEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp173Events

#### SCriPt.LabAPI.Handlers.LuaScp173Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `AddedObserver` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173AddedObserverEventArgs>` |  |
| `AddingObserver` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173AddingObserverEventArgs>` |  |
| `BreakneckSpeedChanged` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173BreakneckSpeedChangedEventArgs>` |  |
| `BreakneckSpeedChanging` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173BreakneckSpeedChangingEventArgs>` |  |
| `CreatedTantrum` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173CreatedTantrumEventArgs>` |  |
| `CreatingTantrum` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173CreatingTantrumEventArgs>` |  |
| `PlayedSound` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173PlayedSoundEventArgs>` |  |
| `PlayingSound` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173PlayingSoundEventArgs>` |  |
| `RemovedObserver` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173RemovedObserverEventArgs>` |  |
| `RemovingObserver` | `System.EventHandler<LabApi.Events.Arguments.Scp173Events.Scp173RemovingObserverEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnAddedObserver` | `OnAddedObserver(LabApi.Events.Arguments.Scp173Events.Scp173AddedObserverEventArgs ev)` | `void` | `public` |
| `OnAddingObserver` | `OnAddingObserver(LabApi.Events.Arguments.Scp173Events.Scp173AddingObserverEventArgs ev)` | `void` | `public` |
| `OnBreakneckSpeedChanged` | `OnBreakneckSpeedChanged(LabApi.Events.Arguments.Scp173Events.Scp173BreakneckSpeedChangedEventArgs ev)` | `void` | `public` |
| `OnBreakneckSpeedChanging` | `OnBreakneckSpeedChanging(LabApi.Events.Arguments.Scp173Events.Scp173BreakneckSpeedChangingEventArgs ev)` | `void` | `public` |
| `OnCreatedTantrum` | `OnCreatedTantrum(LabApi.Events.Arguments.Scp173Events.Scp173CreatedTantrumEventArgs ev)` | `void` | `public` |
| `OnCreatingTantrum` | `OnCreatingTantrum(LabApi.Events.Arguments.Scp173Events.Scp173CreatingTantrumEventArgs ev)` | `void` | `public` |
| `OnPlayedSound` | `OnPlayedSound(LabApi.Events.Arguments.Scp173Events.Scp173PlayedSoundEventArgs ev)` | `void` | `public` |
| `OnPlayingSound` | `OnPlayingSound(LabApi.Events.Arguments.Scp173Events.Scp173PlayingSoundEventArgs ev)` | `void` | `public` |
| `OnRemovedObserver` | `OnRemovedObserver(LabApi.Events.Arguments.Scp173Events.Scp173RemovedObserverEventArgs ev)` | `void` | `public` |
| `OnRemovingObserver` | `OnRemovingObserver(LabApi.Events.Arguments.Scp173Events.Scp173RemovingObserverEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp3114Events

#### SCriPt.LabAPI.Handlers.LuaScp3114Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `Disguised` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114DisguisedEventArgs>` |  |
| `Disguising` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114DisguisingEventArgs>` |  |
| `Revealed` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114RevealedEventArgs>` |  |
| `Revealing` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114RevealingEventArgs>` |  |
| `StartedDance` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114StartedDanceEventArgs>` |  |
| `StartingDance` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114StartingDanceEventArgs>` |  |
| `StrangleAborted` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleAbortedEventArgs>` |  |
| `StrangleAborting` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleAbortingEventArgs>` |  |
| `StrangleStarted` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleStartedEventArgs>` |  |
| `StrangleStarting` | `System.EventHandler<LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleStartingEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnDisguised` | `OnDisguised(LabApi.Events.Arguments.Scp3114Events.Scp3114DisguisedEventArgs ev)` | `void` | `public` |
| `OnDisguising` | `OnDisguising(LabApi.Events.Arguments.Scp3114Events.Scp3114DisguisingEventArgs ev)` | `void` | `public` |
| `OnRevealed` | `OnRevealed(LabApi.Events.Arguments.Scp3114Events.Scp3114RevealedEventArgs ev)` | `void` | `public` |
| `OnRevealing` | `OnRevealing(LabApi.Events.Arguments.Scp3114Events.Scp3114RevealingEventArgs ev)` | `void` | `public` |
| `OnStartedDance` | `OnStartedDance(LabApi.Events.Arguments.Scp3114Events.Scp3114StartedDanceEventArgs ev)` | `void` | `public` |
| `OnStartingDance` | `OnStartingDance(LabApi.Events.Arguments.Scp3114Events.Scp3114StartingDanceEventArgs ev)` | `void` | `public` |
| `OnStrangleAborted` | `OnStrangleAborted(LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleAbortedEventArgs ev)` | `void` | `public` |
| `OnStrangleAborting` | `OnStrangleAborting(LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleAbortingEventArgs ev)` | `void` | `public` |
| `OnStrangleStarted` | `OnStrangleStarted(LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleStartedEventArgs ev)` | `void` | `public` |
| `OnStrangleStarting` | `OnStrangleStarting(LabApi.Events.Arguments.Scp3114Events.Scp3114StrangleStartingEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp914Events

#### SCriPt.LabAPI.Handlers.LuaScp914Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `Activated` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ActivatedEventArgs>` |  |
| `Activating` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ActivatingEventArgs>` |  |
| `KnobChanged` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914KnobChangedEventArgs>` |  |
| `KnobChanging` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914KnobChangingEventArgs>` |  |
| `ProcessedInventoryItem` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ProcessedInventoryItemEventArgs>` |  |
| `ProcessedPickup` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ProcessedPickupEventArgs>` |  |
| `ProcessedPlayer` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ProcessedPlayerEventArgs>` |  |
| `ProcessingInventoryItem` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ProcessingInventoryItemEventArgs>` |  |
| `ProcessingPickup` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ProcessingPickupEventArgs>` |  |
| `ProcessingPlayer` | `System.EventHandler<LabApi.Events.Arguments.Scp914Events.Scp914ProcessingPlayerEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnActivated` | `OnActivated(LabApi.Events.Arguments.Scp914Events.Scp914ActivatedEventArgs ev)` | `void` | `public` |
| `OnActivating` | `OnActivating(LabApi.Events.Arguments.Scp914Events.Scp914ActivatingEventArgs ev)` | `void` | `public` |
| `OnKnobChanged` | `OnKnobChanged(LabApi.Events.Arguments.Scp914Events.Scp914KnobChangedEventArgs ev)` | `void` | `public` |
| `OnKnobChanging` | `OnKnobChanging(LabApi.Events.Arguments.Scp914Events.Scp914KnobChangingEventArgs ev)` | `void` | `public` |
| `OnProcessedInventoryItem` | `OnProcessedInventoryItem(LabApi.Events.Arguments.Scp914Events.Scp914ProcessedInventoryItemEventArgs ev)` | `void` | `public` |
| `OnProcessedPickup` | `OnProcessedPickup(LabApi.Events.Arguments.Scp914Events.Scp914ProcessedPickupEventArgs ev)` | `void` | `public` |
| `OnProcessedPlayer` | `OnProcessedPlayer(LabApi.Events.Arguments.Scp914Events.Scp914ProcessedPlayerEventArgs ev)` | `void` | `public` |
| `OnProcessingInventoryItem` | `OnProcessingInventoryItem(LabApi.Events.Arguments.Scp914Events.Scp914ProcessingInventoryItemEventArgs ev)` | `void` | `public` |
| `OnProcessingPickup` | `OnProcessingPickup(LabApi.Events.Arguments.Scp914Events.Scp914ProcessingPickupEventArgs ev)` | `void` | `public` |
| `OnProcessingPlayer` | `OnProcessingPlayer(LabApi.Events.Arguments.Scp914Events.Scp914ProcessingPlayerEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaScp939Events

#### SCriPt.LabAPI.Handlers.LuaScp939Events

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `Attacked` | `System.EventHandler<LabApi.Events.Arguments.Scp939Events.Scp939AttackedEventArgs>` |  |
| `Attacking` | `System.EventHandler<LabApi.Events.Arguments.Scp939Events.Scp939AttackingEventArgs>` |  |
| `CreatedAmnesticCloud` | `System.EventHandler<LabApi.Events.Arguments.Scp939Events.Scp939CreatedAmnesticCloudEventArgs>` |  |
| `CreatingAmnesticCloud` | `System.EventHandler<LabApi.Events.Arguments.Scp939Events.Scp939CreatingAmnesticCloudEventArgs>` |  |
| `Lunged` | `System.EventHandler<LabApi.Events.Arguments.Scp939Events.Scp939LungedEventArgs>` |  |
| `Lunging` | `System.EventHandler<LabApi.Events.Arguments.Scp939Events.Scp939LungingEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnAttacked` | `OnAttacked(LabApi.Events.Arguments.Scp939Events.Scp939AttackedEventArgs ev)` | `void` | `public` |
| `OnAttacking` | `OnAttacking(LabApi.Events.Arguments.Scp939Events.Scp939AttackingEventArgs ev)` | `void` | `public` |
| `OnCreatedAmnesticCloud` | `OnCreatedAmnesticCloud(LabApi.Events.Arguments.Scp939Events.Scp939CreatedAmnesticCloudEventArgs ev)` | `void` | `public` |
| `OnCreatingAmnesticCloud` | `OnCreatingAmnesticCloud(LabApi.Events.Arguments.Scp939Events.Scp939CreatingAmnesticCloudEventArgs ev)` | `void` | `public` |
| `OnLunged` | `OnLunged(LabApi.Events.Arguments.Scp939Events.Scp939LungedEventArgs ev)` | `void` | `public` |
| `OnLunging` | `OnLunging(LabApi.Events.Arguments.Scp939Events.Scp939LungingEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaServerEvents

#### SCriPt.LabAPI.Handlers.LuaServerEvents

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `BanIssued` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.BanIssuedEventArgs>` |  |
| `BanIssuing` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.BanIssuingEventArgs>` |  |
| `BanRevoked` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.BanRevokedEventArgs>` |  |
| `BanRevoking` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.BanRevokingEventArgs>` |  |
| `BanUpdated` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.BanUpdatedEventArgs>` |  |
| `BanUpdating` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.BanUpdatingEventArgs>` |  |
| `CassieAnnounced` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.CassieAnnouncedEventArgs>` |  |
| `CassieAnnouncing` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.CassieAnnouncingEventArgs>` |  |
| `CassieQueuedScpTermination` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.CassieQueuedScpTerminationEventArgs>` |  |
| `CassieQueuingScpTermination` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.CassieQueuingScpTerminationEventArgs>` |  |
| `CommandExecuted` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.CommandExecutedEventArgs>` |  |
| `CommandExecuting` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.CommandExecutingEventArgs>` |  |
| `ElevatorSequenceChanged` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ElevatorSequenceChangedEventArgs>` |  |
| `ExplosionSpawned` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ExplosionSpawnedEventArgs>` |  |
| `ExplosionSpawning` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ExplosionSpawningEventArgs>` |  |
| `GeneratorActivated` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.GeneratorActivatedEventArgs>` |  |
| `GeneratorActivating` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.GeneratorActivatingEventArgs>` |  |
| `ItemSpawned` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ItemSpawnedEventArgs>` |  |
| `ItemSpawning` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ItemSpawningEventArgs>` |  |
| `LczDecontaminationAnnounced` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.LczDecontaminationAnnouncedEventArgs>` |  |
| `LczDecontaminationStarted` | `System.EventHandler` |  |
| `LczDecontaminationStarting` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.LczDecontaminationStartingEventArgs>` |  |
| `MapGenerated` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.MapGeneratedEventArgs>` |  |
| `MapGenerating` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.MapGeneratingEventArgs>` |  |
| `PickupCreated` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.PickupCreatedEventArgs>` |  |
| `PickupDestroyed` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.PickupDestroyedEventArgs>` |  |
| `ProjectileExploded` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ProjectileExplodedEventArgs>` |  |
| `ProjectileExploding` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.ProjectileExplodingEventArgs>` |  |
| `RoundEnded` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.RoundEndedEventArgs>` |  |
| `RoundEnding` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.RoundEndingEventArgs>` |  |
| `RoundEndingConditionsCheck` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.RoundEndingConditionsCheckEventArgs>` |  |
| `RoundRestarted` | `System.EventHandler` |  |
| `RoundStarted` | `System.EventHandler` |  |
| `RoundStarting` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.RoundStartingEventArgs>` |  |
| `SendingAdminChat` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.SendingAdminChatEventArgs>` |  |
| `SentAdminChat` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.SentAdminChatEventArgs>` |  |
| `WaitingForPlayers` | `System.EventHandler` |  |
| `WaveRespawned` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.WaveRespawnedEventArgs>` |  |
| `WaveRespawning` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.WaveRespawningEventArgs>` |  |
| `WaveTeamSelected` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.WaveTeamSelectedEventArgs>` |  |
| `WaveTeamSelecting` | `System.EventHandler<LabApi.Events.Arguments.ServerEvents.WaveTeamSelectingEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnBanIssued` | `OnBanIssued(LabApi.Events.Arguments.ServerEvents.BanIssuedEventArgs ev)` | `void` | `public` |
| `OnBanIssuing` | `OnBanIssuing(LabApi.Events.Arguments.ServerEvents.BanIssuingEventArgs ev)` | `void` | `public` |
| `OnBanRevoked` | `OnBanRevoked(LabApi.Events.Arguments.ServerEvents.BanRevokedEventArgs ev)` | `void` | `public` |
| `OnBanRevoking` | `OnBanRevoking(LabApi.Events.Arguments.ServerEvents.BanRevokingEventArgs ev)` | `void` | `public` |
| `OnBanUpdated` | `OnBanUpdated(LabApi.Events.Arguments.ServerEvents.BanUpdatedEventArgs ev)` | `void` | `public` |
| `OnBanUpdating` | `OnBanUpdating(LabApi.Events.Arguments.ServerEvents.BanUpdatingEventArgs ev)` | `void` | `public` |
| `OnCassieAnnounced` | `OnCassieAnnounced(LabApi.Events.Arguments.ServerEvents.CassieAnnouncedEventArgs ev)` | `void` | `public` |
| `OnCassieAnnouncing` | `OnCassieAnnouncing(LabApi.Events.Arguments.ServerEvents.CassieAnnouncingEventArgs ev)` | `void` | `public` |
| `OnCassieQueuedScpTermination` | `OnCassieQueuedScpTermination(LabApi.Events.Arguments.ServerEvents.CassieQueuedScpTerminationEventArgs ev)` | `void` | `public` |
| `OnCassieQueuingScpTermination` | `OnCassieQueuingScpTermination(LabApi.Events.Arguments.ServerEvents.CassieQueuingScpTerminationEventArgs ev)` | `void` | `public` |
| `OnCommandExecuted` | `OnCommandExecuted(LabApi.Events.Arguments.ServerEvents.CommandExecutedEventArgs ev)` | `void` | `public` |
| `OnCommandExecuting` | `OnCommandExecuting(LabApi.Events.Arguments.ServerEvents.CommandExecutingEventArgs ev)` | `void` | `public` |
| `OnElevatorSequenceChanged` | `OnElevatorSequenceChanged(LabApi.Events.Arguments.ServerEvents.ElevatorSequenceChangedEventArgs ev)` | `void` | `public` |
| `OnExplosionSpawned` | `OnExplosionSpawned(LabApi.Events.Arguments.ServerEvents.ExplosionSpawnedEventArgs ev)` | `void` | `public` |
| `OnExplosionSpawning` | `OnExplosionSpawning(LabApi.Events.Arguments.ServerEvents.ExplosionSpawningEventArgs ev)` | `void` | `public` |
| `OnGeneratorActivated` | `OnGeneratorActivated(LabApi.Events.Arguments.ServerEvents.GeneratorActivatedEventArgs ev)` | `void` | `public` |
| `OnGeneratorActivating` | `OnGeneratorActivating(LabApi.Events.Arguments.ServerEvents.GeneratorActivatingEventArgs ev)` | `void` | `public` |
| `OnItemSpawned` | `OnItemSpawned(LabApi.Events.Arguments.ServerEvents.ItemSpawnedEventArgs ev)` | `void` | `public` |
| `OnItemSpawning` | `OnItemSpawning(LabApi.Events.Arguments.ServerEvents.ItemSpawningEventArgs ev)` | `void` | `public` |
| `OnLczDecontaminationAnnounced` | `OnLczDecontaminationAnnounced(LabApi.Events.Arguments.ServerEvents.LczDecontaminationAnnouncedEventArgs ev)` | `void` | `public` |
| `OnLczDecontaminationStarted` | `OnLczDecontaminationStarted()` | `void` | `public` |
| `OnLczDecontaminationStarting` | `OnLczDecontaminationStarting(LabApi.Events.Arguments.ServerEvents.LczDecontaminationStartingEventArgs ev)` | `void` | `public` |
| `OnMapGenerated` | `OnMapGenerated(LabApi.Events.Arguments.ServerEvents.MapGeneratedEventArgs ev)` | `void` | `public` |
| `OnMapGenerating` | `OnMapGenerating(LabApi.Events.Arguments.ServerEvents.MapGeneratingEventArgs ev)` | `void` | `public` |
| `OnPickupCreated` | `OnPickupCreated(LabApi.Events.Arguments.ServerEvents.PickupCreatedEventArgs ev)` | `void` | `public` |
| `OnPickupDestroyed` | `OnPickupDestroyed(LabApi.Events.Arguments.ServerEvents.PickupDestroyedEventArgs ev)` | `void` | `public` |
| `OnProjectileExploded` | `OnProjectileExploded(LabApi.Events.Arguments.ServerEvents.ProjectileExplodedEventArgs ev)` | `void` | `public` |
| `OnProjectileExploding` | `OnProjectileExploding(LabApi.Events.Arguments.ServerEvents.ProjectileExplodingEventArgs ev)` | `void` | `public` |
| `OnRoundEnded` | `OnRoundEnded(LabApi.Events.Arguments.ServerEvents.RoundEndedEventArgs ev)` | `void` | `public` |
| `OnRoundEnding` | `OnRoundEnding(LabApi.Events.Arguments.ServerEvents.RoundEndingEventArgs ev)` | `void` | `public` |
| `OnRoundEndingConditionsCheck` | `OnRoundEndingConditionsCheck(LabApi.Events.Arguments.ServerEvents.RoundEndingConditionsCheckEventArgs ev)` | `void` | `public` |
| `OnRoundRestarted` | `OnRoundRestarted()` | `void` | `public` |
| `OnRoundStarted` | `OnRoundStarted()` | `void` | `public` |
| `OnRoundStarting` | `OnRoundStarting(LabApi.Events.Arguments.ServerEvents.RoundStartingEventArgs ev)` | `void` | `public` |
| `OnSendingAdminChat` | `OnSendingAdminChat(LabApi.Events.Arguments.ServerEvents.SendingAdminChatEventArgs ev)` | `void` | `public` |
| `OnSentAdminChat` | `OnSentAdminChat(LabApi.Events.Arguments.ServerEvents.SentAdminChatEventArgs ev)` | `void` | `public` |
| `OnWaitingForPlayers` | `OnWaitingForPlayers()` | `void` | `public` |
| `OnWaveRespawned` | `OnWaveRespawned(LabApi.Events.Arguments.ServerEvents.WaveRespawnedEventArgs ev)` | `void` | `public` |
| `OnWaveRespawning` | `OnWaveRespawning(LabApi.Events.Arguments.ServerEvents.WaveRespawningEventArgs ev)` | `void` | `public` |
| `OnWaveTeamSelected` | `OnWaveTeamSelected(LabApi.Events.Arguments.ServerEvents.WaveTeamSelectedEventArgs ev)` | `void` | `public` |
| `OnWaveTeamSelecting` | `OnWaveTeamSelecting(LabApi.Events.Arguments.ServerEvents.WaveTeamSelectingEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.LuaWarheadEvents

#### SCriPt.LabAPI.Handlers.LuaWarheadEvents

- **Kind:** Class

## Events

| Name | Handler Type | Static |
|---|---|---|
| `Detonated` | `System.EventHandler<LabApi.Events.Arguments.WarheadEvents.WarheadDetonatedEventArgs>` |  |
| `Detonating` | `System.EventHandler<LabApi.Events.Arguments.WarheadEvents.WarheadDetonatingEventArgs>` |  |
| `Started` | `System.EventHandler<LabApi.Events.Arguments.WarheadEvents.WarheadStartedEventArgs>` |  |
| `Starting` | `System.EventHandler<LabApi.Events.Arguments.WarheadEvents.WarheadStartingEventArgs>` |  |
| `Stopped` | `System.EventHandler<LabApi.Events.Arguments.WarheadEvents.WarheadStoppedEventArgs>` |  |
| `Stopping` | `System.EventHandler<LabApi.Events.Arguments.WarheadEvents.WarheadStoppingEventArgs>` |  |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `OnDetonated` | `OnDetonated(LabApi.Events.Arguments.WarheadEvents.WarheadDetonatedEventArgs ev)` | `void` | `public` |
| `OnDetonating` | `OnDetonating(LabApi.Events.Arguments.WarheadEvents.WarheadDetonatingEventArgs ev)` | `void` | `public` |
| `OnStarted` | `OnStarted(LabApi.Events.Arguments.WarheadEvents.WarheadStartedEventArgs ev)` | `void` | `public` |
| `OnStarting` | `OnStarting(LabApi.Events.Arguments.WarheadEvents.WarheadStartingEventArgs ev)` | `void` | `public` |
| `OnStopped` | `OnStopped(LabApi.Events.Arguments.WarheadEvents.WarheadStoppedEventArgs ev)` | `void` | `public` |
| `OnStopping` | `OnStopping(LabApi.Events.Arguments.WarheadEvents.WarheadStoppingEventArgs ev)` | `void` | `public` |
| `RegisterEvents` | `RegisterEvents()` | `void` | `public` |
| `RegisterEventTypes` | `RegisterEventTypes()` | `void` | `public` |
| `UnregisterEvents` | `UnregisterEvents()` | `void` | `public` |


### SCriPt.LabAPI.Handlers.ScriptLoader

#### SCriPt.LabAPI.Handlers.ScriptLoader

- **Kind:** Class

## Properties

| Name | Type | Get | Set | Static |
|---|---|---|---|---|
| `Globals` | `System.Collections.Generic.Dictionary<string, MoonSharp.Interpreter.DynValue>` | `public` |  | `yes` |
| `SandboxLevel` | `MoonSharp.Interpreter.CoreModules` | `public` |  | `yes` |
| `ScriptPathParent` | `System.IO.DirectoryInfo` | `public` |  | `yes` |

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `AddGlobalsToScript` | `AddGlobalsToScript(SCriPt.LabAPI.API.Lua.Objects.ScriptHandler script)` | `void` | `static public` |
| `AddStaticGlobal` | `AddStaticGlobal<T>(string globalName)` | `void` | `static public` |
| `AddStaticGlobal` | `AddStaticGlobal(string globalName, System.Type type)` | `void` | `static public` |
| `CreateScriptByCommand` | `CreateScriptByCommand(string command)` | `void` | `static public` |
| `Initialize` | `Initialize()` | `void` | `static public` |
| `LoadScripts` | `LoadScripts()` | `void` | `static public` |
| `SetupStaticGlobals` | `SetupStaticGlobals()` | `void` | `static public` |
| `UnloadAllScripts` | `UnloadAllScripts()` | `void` | `static public` |
| `UnloadScript` | `UnloadScript(string scriptName)` | `void` | `static public` |


## SCriPt.LabAPI.Utils

### SCriPt.LabAPI.Utils.CollectionExtensions

#### SCriPt.LabAPI.Utils.CollectionExtensions

- **Kind:** Class

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `Random` | `Random(System.Collections.Generic.IReadOnlyCollection<LabApi.Features.Wrappers.Player> players)` | `LabApi.Features.Wrappers.Player` | `static public` |


### SCriPt.LabAPI.Utils.MarkdownDocGen

#### SCriPt.LabAPI.Utils.MarkdownDocGen

- **Kind:** Class

## Methods

| Name | Signature | Returns | Modifiers |
|---|---|---|---|
| `PrintAssembly` | `PrintAssembly(System.Reflection.Assembly assembly, System.IO.TextWriter writer, System.Func<System.Type, bool> typeFilter = null)` | `void` | `static public` |
| `PrintTypeInfo` | `PrintTypeInfo(System.Type type, System.IO.TextWriter writer)` | `void` | `static public` |


