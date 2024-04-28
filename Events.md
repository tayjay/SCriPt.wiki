Events can be subscribed to in order to run code when a certain action is taken in game. To use this, you need to create a function that will accept the arguments given by the event
```lua
function MyFunction(args)
    -- Do something
end
```
Then you can subscribe/unsubscribed to the event like so
```lua
Events.Item.KeycardInteracting:add(MyFunction)
Events.Item.KeycardInteracting:remove(MyFunction)
```
When the event is triggered, your function will be called. Information on what arguments are passed to the function can be found in the event's documentation below.

Some events have an alias associated. For example, `Events.Scp049...` can also be accessed as `Events.Doctor...`

## Cassie
Events related to the in-game announcer.

`Events.Cassie.*`

### SendingCassieMessage

| Type | Member   |
| --- |----------|
| string | Words    |
| bool | MakeHold |
| bool | MakeNoise |
| bool | IsAllowed |
---

## Command
Events related to commands being received and executed.

`Events.Command.*`

### RemoteAdminCommand

| Type | Member   |
| --- |----------|
| ICommandSender | Sender |
| string | Command |
| string[] | Arguments |

### RemoteAdminCommandExecuted

| Type | Member    |
| --- |-----------|
| ICommandSender | Sender    |
| string | Command   |
| string[] | Arguments |
| bool | Result    |
| string | Response  |

### ConsoleCommand

| Type | Member   |
| --- |----------|
| ICommandSender | Sender |
| string | Command |
| string[] | Arguments |

### ConsoleCommandExecuted

| Type | Member    |
| --- |-----------|
| ICommandSender | Sender    |
| string | Command   |
| string[] | Arguments |
| bool | Result    |
| string | Response  |

### PlayerGameConsoleCommand

| Type | Member   |
| --- |----------|
| Player | Player |
| string | Command |
| string[] | Arguments |

### PlayerGameConsoleCommandExecuted

| Type | Member    |
| --- |-----------|
| Player | Player    |
| string | Command   |
| string[] | Arguments |
| bool | Result    |
| string | Response  |


## Item

`Events.Item.*`

### ChangingAmmo

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| byte | OldAmmo |
| byte | NewAmmo |
| bool | IsAllowed |

### ChangingAttachments

| Type | Member   |
| --- |----------|
| IEnumerable<AttachmentIdentifier> | CurrentAttachmentIdentifiers |
| List<AttachmentIdentifier> | NewAttachmentIdentifiers |
| uint | CurrentCode |
| uint | NewCode |
| bool | IsAllowed |
| Firearm | Firearm |
| Item | Item |
| Player | Player |

### ReceivingPreference

| Type | Member   |
| --- |----------|
| FirearmType | Item |
| IEnumerable<AttachmentIdentifier> | CurrentAttachmentIdentifiers |
| List<AttachmentIdentifier> | NewAttachmentIdentifiers |
| uint | CurrentCode |
| uint | NewCode |
| bool | IsAllowed |
| Player | Player |

### KeycardInteracting

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| Player | Player |
| Door | Door |
| bool | IsAllowed |

### Swinging

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |

### ChargingJailbird

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |

### UsingRadioPickupBattery

| Type | Member   |
| --- |----------|
| bool | IsAllowed |
| Pickup | Pickup |
| RadioPickup | RadioPickup |
| float | Drain |
---
## Map

`Events.Map.*`

### PlacingBulletHole

| Type | Member   |
| --- |----------|
| Vector3 | Position |
| Quaternion | Rotation |
| bool | IsAllowed |
| Player | Player |
    
### PlacingBlood
    
| Type | Member   |
| --- |----------|
| Player | Player |
| Player | Target |
| Vector3 | Position |
| bool | IsAllowed |
    
### AnnouncingDecontamination

| Type | Member   |
| --- |----------|
| int | Id |
| DecontaminationState | State |
| DecontaminationController.DecontaminationPhase.PhaseFunction | PhaseFunction |

### AnnouncingScpTermination

| Type | Member   |
| --- |----------|
| Role | Role |
| string | TerminationCause |
| Player | Player |
| Player | Attacker |
| CustomDamageHandler | DamageHandler |
| bool | IsAllowed |

### AnnouncingNtfEntrance

| Type | Member   |
| --- |----------|
| int | ScpsLeft |
| string | UnitName |
| int | UnitNumber |
| bool | IsAllowed |

### GeneratorActivating

| Type | Member   |
| --- |----------|
| Generator | Generator |
| bool | IsAllowed |

### Decontaminating

| Type | Member   |
| --- |----------|
| bool | IsAllowed |

### ExplodingGrenade

| Type | Member   |
| --- |----------|
| Vector3 | Position |
| List<Player> | TargetsToAffect |
| EffectGrenadeProjectile | Projectile |
| bool | IsAllowed |
| Player | Player |

### SpawningItem

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| bool | ShouldInitiallySpawn |
| Door | TriggerDoor |
| bool | IsAllowed |

### FillingLocker

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| LockerChamber | LockerChamber |
| bool | IsAllowed |

### Generated

| Type | Member   |
| --- |----------|


### ChangingIntoGrenade

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| ItemType | Type |
| bool | IsAllowed |

### ChangedIntoGrenade

| Type | Member   |
| --- |----------|
| GrenadePickup | Pickup |
| Projectile | Projectile |
| double | FuseTime (DEPRICATED) |

### TurningOffLights

| Type | Member   |
| --- |----------|
| RoomLightController | RoomLightController |
| float | Duration |
| bool | IsAllowed |

### PickupAdded

| Type | Member   |
| --- |----------|
| Pickup | Pickup |

### PickupDestroyed
    
| Type | Member   |
| --- |----------|
| Pickup | Pickup |

### SpawningTeamVehicle

| Type | Member   |
| --- |----------|
| SpawnableTeamType | Team |
| bool | IsAllowed |
---
## Player

`Events.Player.*`

### PreAuthenticating

| Type | Member   |
| --- |----------|
| string | UserId |
| string | IpAddress |
| long | Expiration |
| CentralAuthPreauthFlags | Flags |
| string | Country |
| byte[] | Signature |
| int | ReaderStartPosition |
| ConnectionRequest | Request |
| bool | IsAllowed |

### ReservedSlot

| Type | Member   |
| --- |----------|
| string | UserId |
| bool | HasReservedSlot |

### Kicking

| Type | Member   |
| --- |----------|
| Player | Target |
| string | Reason |
| string | FullMessage |
| bool | IsAllowed |

### Kicked

| Type | Member   |
| --- |----------|
| Player | Player |
| string | Reason |
    
### Banning
    
| Type | Member   |
| --- |----------|
| long | Duration |
| Player | Target |
| string | Reason |
| string | FullMessage |
| bool | IsAllowed |
| Player | Player |

### Banned

| Type | Member   |
| --- |----------|
| Player | Target |
| Player | Player |
| BanDetails | Details |
| BanHandler.BanType | Type |
| bool | IsForced |
    
### EarningAchievement

| Type | Member   |
| --- |----------|
| AchievementName | AchievementName |
| bool | IsAllowed |
| Player | Player |

### UsingItem

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |
| float | Cooldown |
| bool | IsAllowed |

### UsingItemCompleted

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |
| bool | IsAllowed |

### UsedItem

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |


### CancellingItemUse

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |
| bool | IsAllowed |

### CancelledItemUse

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |

### Interacted

| Type | Member   |
| --- |----------|
| Player | Player |

### SpawnedRagdoll

| Type | Member   |
| --- |----------|
| Vector3 | Position |
| Quaternion | Rotation |
| RoleTypeId | Role |
| double | CreationTime |
| string | Nickname |
| RagdollData | Info |
| DamageHandlerBase | DamageHandlerBase |
| Ragdoll | Ragdoll |
| Player | Player |

### ActivatingWarheadPanel

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |

### ActivatingWorkstation

| Type | Member   |
| --- |----------|
| Player | Player |
| WorkstationController | WorkstationController |
| WorkstationController.WorkstationStatus| Status |
| bool | IsAllowed |

### DeactivatingWorkstation

| Type | Member   |
| --- |----------|
| Player | Player |
| WorkstationController | WorkstationController |
| WorkstationController.WorkstationStatus| Status |
| bool | IsAllowed |

### Joined

| Type | Member   |
| --- |----------|
| Player | Player |

### Verified

| Type | Member   |
| --- |----------|
| Player | Player |

### Left

| Type | Member   |
| --- |----------|
| Player | Player |

### Destroying

| Type | Member   |
| --- |----------|
| Player | Player |

### Hurting

| Type | Member   |
| --- |----------|
| Player | Player   |
| Player | Attacker |
| float | Amount |
| CustomDamageHandler | DamageHandler |
| bool | IsAllowed |

### Hurt

| Type | Member   |
| --- |----------|
| Player | Player   |
| Player | Attacker |
| float | Amount |
| PlayerStatsSystem.DamageHandlerBase.HandlerOutput | HandlerOutput |
| CustomDamageHandler | DamageHandler |

### Dying

| Type | Member                     |
| --- |----------------------------|
| List<Item> | ItemsToDrop (Set Obsolete) |
| Player | Player                   |
| Player | Attacker                 |
| CustomDamageHandler | DamageHandler |
| bool | IsAllowed                 |

### Died

| Type | Member   |
| --- |----------|
| Player | Player   |
| Player | Attacker |
| RoleTypeId | TargetOldRole |
| CustomDamageHandler | DamageHandler |

### ChangingRole

| Type       | Member   |
|------------|----------|
| Player     | Player |
| RoleTypeId | NewRole |
| SpawnReason | Reason |
| List<ItemType> | Items |
| Dictionary<ItemType, short> | Ammo |
| bool | ShouldPreserveInventory |
| RoleSpawnFlags | SpawnFlags |
| bool | IsAllowed |

### ThrownProjectile

| Type | Member   |
| --- |----------|
| Player | Player |
| Throwable | Throwable |
| Item | Item |
| Pickup | Pickup |

### ThrowingRequest

| Type | Member   |
| --- |----------|
| Player | Player |
| Throwable | Throwable |
| Item | Item |
| ThrowRequest | RequestType |

### DroppingItem

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |
| bool | IsThrown |

### DroppedItem

| Type | Member   |
| --- |----------|
| Player | Player |
| Pickup | Pickup |
| bool | WasThrown |

### DroppingNothing

| Type | Member   |
| --- |----------|
| Player | Player |

### PickingUpItem

| Type | Member   |
| --- |----------|
| Player | Player |
| Pickup | Pickup |
| bool | IsAllowed |

### Handcuffing

| Type | Member   |
| --- |----------|
| Player | Player |
| Player | Target |
| bool | IsAllowed |

### RemovingHandcuffs

| Type | Member   |
| --- |----------|
| Player | Player |
| Player | Target |
| bool | IsAllowed |

### IntercomSpeaking

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |

### Shot

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| HitboxIdentity | Hitbox |
| float | Damage |
| float | Distance |
| Vector3 | Position |
| RaycastHit | RaycastHit |
| Player | Target |
| bool | CanHurt |

### Shooting

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| ShotMessage | ShotMessage |
| uint | TargetNetId |
| bool | IsAllowed |


### EnteringPocketDimension

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |
| Player | Scp106 |

### EscapingPocketDimension

| Type | Member   |
| --- |----------|
| Player | Player |
| Vector3 | TeleportPosition |
| bool | IsAllowed |

### FailingEscapePocketDimension

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |
| PocketDimensionTeleport | Teleporter |

### EnteringKillerCollision

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |

### ReloadingWeapon

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| bool | IsAllowed |

### Spawning

| Type | Member   |
| --- |----------|
| Player | Player |
| Role | OldRole |
| Vector3 | Position |
| float | HorizontalRotation |

### Spawned

| Type | Member   |
| --- |----------|
| Player | Player |
| Role | OldRole |
| SpawnReason | Reason |
| RoleSpawnFlags | SpawnFlags |

### ChangedItem

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| Item | OldItem |

### ChangingItem

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |

### ChangingGroup

| Type | Member   |
| --- |----------|
| Player | Player |
| UserGroup | NewGroup |
| bool | IsAllowed |

### InteractingDoor

| Type | Member   |
| --- |----------|
| Player | Player |
| Door | Door |
| bool | IsAllowed |

### InteractingElevator

| Type | Member   |
| --- |----------|
| Player | Player |
| ElevatorChamber | Elevator |
| Lift | Lift |
| bool | IsAllowed |

### InteractingLocker

| Type | Member   |
| --- |----------|
| Player | Player |
| Locker | Locker |
| LockerChamber | Chamber |
| byte | ChamberId |
| bool | IsAllowed |


### TriggeringTesla

| Type | Member   |
| --- |----------|
| Player | Player |
| TeslaGate | Tesla |
| bool | IsInHurtingRange |
| bool | IsTriggerable |
| bool | IsInIdleRange |
| bool | IsAllowed |
| bool | DisableTesla |

### UnlockingGenerator

### OpeningGenerator

### ClosingGenerator

### ActivatingGenerator

### StoppingGenerator

### ReceivingEffect

### IssuingMute

### RevokingMute

### UsingRadioBattery

### ChangingRadioPreset

### UsingMicroHIDEnergy

### DroppingAmmo

### DroppedAmmo

### InteractingShootingTarget

### DamagingShootingTarget

### FlippingCoin

### TogglingFlashlight

### UnloadingWeapon

### AimingDownSight

### TogglingWeaponFlashlight

### DryfiringWeapon

### VoiceChatting

### MakingNoise

### Jumping

### Landing

### Transmitting

### ChangingMoveState

### ChangingSpectatedPlayer

### TogglingNoClip

### TogglingOverwatch

### TogglingRadio

### SearchingPickup

### SendingAdminChatMessage

### PlayerDamageWindow

### DamagingDoor

### ItemAdded

### ItemRemoved

### KillingPlayer

### EnteringEnvironmentalHazard

### StayingOnEnvironmentalHazard

### ExitingEnvironmentalHazard

### ChangingNickname

---

## Scp049 (Doctor)

`Events.Scp049.*` or `Events.Doctor.*`

### FinishingRecall

### StartingRecall

### ActivatingSense

### SendingCall

### Attacking

---

## Scp0492 (Zombie)

`Events.Scp0492.*` or `Events.Zombie.*`

### TriggeringBloodlust

### ConsumedCorpse

### ConsumingCorpse

---

## Scp079 (Computer/Camera)

`Events.Scp079.*` or `Events.Computer.*` or `Events.Camera.*`

### ChangingCamera

### GainingExperience

### GainingLevel

### InteractingTesla

### TriggeringDoor

### ElevatorTeleporting

### LockingDown

### ChangingSpeakerStatus

### Recontained

### Pinging

### RoomBlackout

### ZoneBlackout

---

## Scp096 (ShyGuy)

`Events.Scp096.*` or `Events.ShyGuy.*`

### Enraging

### CalmingDown

### AddingTarget

### StartPryingGate

### Charging

### TryingNotToCry

---

## Scp106 (Larry/OldMan)

`Events.Scp106.*` or `Events.Larry.*` or `Events.OldMan.*`

### **Attacking**

### **Teleporting**

### **Stalking**

### **ExitStalking**

---

## Scp173 (Peanut)

`Events.Scp173 .*` or `Events.Peanut.*`

### **Blinking**

### **BlinkingRequest**

### **PlacingTantrum**

### **UsingBreakneckSpeeds**

---
## Scp244 (Vase)

`Events.Scp244 .*` or `Events.Vase.*`

### **UsingScp244**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |
| Scp244 | Scp244 |

### **DamagingScp244**

| Type | Member   |
| --- |----------|
| Scp244Pickup | Pickup |
| DamageHandler | Handler |
| bool | IsAllowed |

### **OpeningScp244**

| Type | Member   |
| --- |----------|
| Scp244Pickup | Pickup |
| bool | IsAllowed |

---

## Scp330 (Candy)

`Events.Scp330 .*` or `Events.Candy.*`

### **InteractingScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| CandyKindID | Candy |
| bool | IsAllowed |
| int | UsageCount |
| bool | ShouldSever |

### **DroppingScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| CandyKindID | Candy |
| bool | IsAllowed |
| Scp330 | Scp330 |

### **EatingScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| ICandy | Candy |
| bool | IsAllowed |

### **EatenScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| ICandy | Candy |

---

## Scp914

`Events.Scp914.*`

### **UpgradingPickup**

### **UpgradingInventoryItem**

### **UpgradingPlayer**

### **Activating**

---

## Scp939 (Dog)

`Events.Scp939.*` or `Events.Dog.*`

### **ChangingFocus**

### **Lunging**

### **PlacingAmnesticCloud**

### **PlayingVoice**

### **SavingVoice**

### **PlayingSound**

### **Clawed**

### **ValidatingVisibility**

---

## Scp3114 (Skeleton)

`Events.Scp3114.*` or `Events.Skeleton.*`

### **Disguising**

### **Disguised**

### **TryUseBody**

### **Revealed**

### **Revealing**

### **VoiceLines**

---

## Server

`Events.Server.*`

### **WaitingForPlayers**

### **RoundStarted**

### **EndingRound**

### **RoundEnded**

### **RestartingRound**

### **ReportingCheater**

### **RespawningTeam**

### **AddingUnitName**

### **LocalReporting**

### **ChoosingStartTeamQueue**

### **ReloadedConfigs**

### **ReloadedTranslations**

### **ReloadedGameplay**

### **ReloadedRA**

### **ReloadedPlugins**

### **ReloadedPermissions**

---

## Warhead

`Events.Warhead.*`

### **Stopping**

### **Starting**

### **ChangingLeverStatus**

### **Detonated**

### **Detonating**
