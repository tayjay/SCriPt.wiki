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

**Events.Cassie.SendingCassieMessage**

| Type | Member   |
| --- |----------|
| string | Words    |
| bool | MakeHold |
| bool | MakeNoise |
| bool | IsAllowed |
---

## Command
Events related to commands being received and executed.

**Events.Command.RemoteAdminCommand**

| Type | Member   |
| --- |----------|
| ICommandSender | Sender |
| string | Command |
| string[] | Arguments |

**Events.Command.RemoteAdminCommandExecuted**

| Type | Member    |
| --- |-----------|
| ICommandSender | Sender    |
| string | Command   |
| string[] | Arguments |
| bool | Result    |
| string | Response  |

**Events.Command.ConsoleCommand**

| Type | Member   |
| --- |----------|
| ICommandSender | Sender |
| string | Command |
| string[] | Arguments |

**Events.Command.ConsoleCommandExecuted**

| Type | Member    |
| --- |-----------|
| ICommandSender | Sender    |
| string | Command   |
| string[] | Arguments |
| bool | Result    |
| string | Response  |

**Events.Command.PlayerGameConsoleCommand**

| Type | Member   |
| --- |----------|
| Player | Player |
| string | Command |
| string[] | Arguments |

**Events.Command.PlayerGameConsoleCommandExecuted**

| Type | Member    |
| --- |-----------|
| Player | Player    |
| string | Command   |
| string[] | Arguments |
| bool | Result    |
| string | Response  |


## Item
**Events.Item.ChangingAmmo**

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| byte | OldAmmo |
| byte | NewAmmo |
| bool | IsAllowed |

**Events.Item.ChangingAttachments**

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

**Events.Item.ReceivingPreference**

| Type | Member   |
| --- |----------|
| FirearmType | Item |
| IEnumerable<AttachmentIdentifier> | CurrentAttachmentIdentifiers |
| List<AttachmentIdentifier> | NewAttachmentIdentifiers |
| uint | CurrentCode |
| uint | NewCode |
| bool | IsAllowed |
| Player | Player |

**Events.Item.KeycardInteracting**

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| Player | Player |
| Door | Door |
| bool | IsAllowed |

**Events.Item.Swinging**

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |

**Events.Item.ChargingJailbird**

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |

**Events.Item.UsingRadioPickupBattery**

| Type | Member   |
| --- |----------|
| bool | IsAllowed |
| Pickup | Pickup |
| RadioPickup | RadioPickup |
| float | Drain |
---
## Map
**Events.Map.PlacingBulletHole**

| Type | Member   |
| --- |----------|
| Vector3 | Position |
| Quaternion | Rotation |
| bool | IsAllowed |
| Player | Player |
    
**Events.Map.PlacingBlood**
    
| Type | Member   |
| --- |----------|
| Player | Player |
| Player | Target |
| Vector3 | Position |
| bool | IsAllowed |
    
**Events.Map.AnnouncingDecontamination**

| Type | Member   |
| --- |----------|
| int | Id |
| DecontaminationState | State |
| DecontaminationController.DecontaminationPhase.PhaseFunction | PhaseFunction |

**Events.Map.AnnouncingScpTermination**

| Type | Member   |
| --- |----------|
| Role | Role |
| string | TerminationCause |
| Player | Player |
| Player | Attacker |
| CustomDamageHandler | DamageHandler |
| bool | IsAllowed |

**Events.Map.AnnouncingNtfEntrance**

| Type | Member   |
| --- |----------|
| int | ScpsLeft |
| string | UnitName |
| int | UnitNumber |
| bool | IsAllowed |

**Events.Map.GeneratorActivating**

| Type | Member   |
| --- |----------|
| Generator | Generator |
| bool | IsAllowed |

**Events.Map.Decontaminating**

| Type | Member   |
| --- |----------|
| bool | IsAllowed |

**Events.Map.ExplodingGrenade**

| Type | Member   |
| --- |----------|
| Vector3 | Position |
| List<Player> | TargetsToAffect |
| EffectGrenadeProjectile | Projectile |
| bool | IsAllowed |
| Player | Player |

**Events.Map.SpawningItem**

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| bool | ShouldInitiallySpawn |
| Door | TriggerDoor |
| bool | IsAllowed |

**Events.Map.FillingLocker**

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| LockerChamber | LockerChamber |
| bool | IsAllowed |

**Events.Map.Generated**

| Type | Member   |
| --- |----------|


**Events.Map.ChangingIntoGrenade**

| Type | Member   |
| --- |----------|
| Pickup | Pickup |
| ItemType | Type |
| bool | IsAllowed |

**Events.Map.ChangedIntoGrenade**

| Type | Member   |
| --- |----------|
| GrenadePickup | Pickup |
| Projectile | Projectile |
| double | FuseTime (DEPRICATED) |

**Events.Map.TurningOffLights**

| Type | Member   |
| --- |----------|
| RoomLightController | RoomLightController |
| float | Duration |
| bool | IsAllowed |

**Events.Map.PickupAdded**

| Type | Member   |
| --- |----------|
| Pickup | Pickup |

**Events.Map.PickupDestroyed**
    
| Type | Member   |
| --- |----------|
| Pickup | Pickup |

**Events.Map.SpawningTeamVehicle**

| Type | Member   |
| --- |----------|
| SpawnableTeamType | Team |
| bool | IsAllowed |
---
## Player

**Events.Player.PreAuthenticating**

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

**Events.Player.ReservedSlot**

| Type | Member   |
| --- |----------|
| string | UserId |
| bool | HasReservedSlot |

**Events.Player.Kicking**

| Type | Member   |
| --- |----------|
| Player | Target |
| string | Reason |
| string | FullMessage |
| bool | IsAllowed |

**Events.Player.Kicked**

| Type | Member   |
| --- |----------|
| Player | Player |
| string | Reason |
    
**Events.Player.Banning**
    
| Type | Member   |
| --- |----------|
| long | Duration |
| Player | Target |
| string | Reason |
| string | FullMessage |
| bool | IsAllowed |
| Player | Player |

**Events.Player.Banned**

| Type | Member   |
| --- |----------|
| Player | Target |
| Player | Player |
| BanDetails | Details |
| BanHandler.BanType | Type |
| bool | IsForced |
    
**Events.Player.EarningAchievement**

| Type | Member   |
| --- |----------|
| AchievementName | AchievementName |
| bool | IsAllowed |
| Player | Player |

**Events.Player.UsingItem**

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |
| float | Cooldown |
| bool | IsAllowed |

**Events.Player.UsingItemCompleted**

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |
| bool | IsAllowed |

**Events.Player.UsedItem**

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |


**Events.Player.CancellingItemUse**

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |
| bool | IsAllowed |

**Events.Player.CancelledItemUse**

| Type | Member   |
| --- |----------|
| Usable | Usable |
| Item | Item |
| Player | Player |

**Events.Player.Interacted**

| Type | Member   |
| --- |----------|
| Player | Player |

**Events.Player.SpawnedRagdoll**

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

**Events.Player.ActivatingWarheadPanel**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |

**Events.Player.ActivatingWorkstation**

| Type | Member   |
| --- |----------|
| Player | Player |
| WorkstationController | WorkstationController |
| WorkstationController.WorkstationStatus| Status |
| bool | IsAllowed |

**Events.Player.DeactivatingWorkstation**

| Type | Member   |
| --- |----------|
| Player | Player |
| WorkstationController | WorkstationController |
| WorkstationController.WorkstationStatus| Status |
| bool | IsAllowed |

**Events.Player.Joined**

| Type | Member   |
| --- |----------|
| Player | Player |

**Events.Player.Verified**

| Type | Member   |
| --- |----------|
| Player | Player |

**Events.Player.Left**

| Type | Member   |
| --- |----------|
| Player | Player |

**Events.Player.Destroying**

| Type | Member   |
| --- |----------|
| Player | Player |

**Events.Player.Hurting**

| Type | Member   |
| --- |----------|
| Player | Player   |
| Player | Attacker |
| float | Amount |
| CustomDamageHandler | DamageHandler |
| bool | IsAllowed |

**Events.Player.Hurt**

| Type | Member   |
| --- |----------|
| Player | Player   |
| Player | Attacker |
| float | Amount |
| PlayerStatsSystem.DamageHandlerBase.HandlerOutput | HandlerOutput |
| CustomDamageHandler | DamageHandler |

**Events.Player.Dying**

| Type | Member                     |
| --- |----------------------------|
| List<Item> | ItemsToDrop (Set Obsolete) |
| Player | Player                   |
| Player | Attacker                 |
| CustomDamageHandler | DamageHandler |
| bool | IsAllowed                 |

**Events.Player.Died**

| Type | Member   |
| --- |----------|
| Player | Player   |
| Player | Attacker |
| RoleTypeId | TargetOldRole |
| CustomDamageHandler | DamageHandler |

**Events.Player.ChangingRole**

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

**Events.Player.ThrownProjectile**

| Type | Member   |
| --- |----------|
| Player | Player |
| Throwable | Throwable |
| Item | Item |
| Pickup | Pickup |

**Events.Player.ThrowingRequest**

| Type | Member   |
| --- |----------|
| Player | Player |
| Throwable | Throwable |
| Item | Item |
| ThrowRequest | RequestType |

**Events.Player.DroppingItem**

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |
| bool | IsThrown |

**Events.Player.DroppedItem**

| Type | Member   |
| --- |----------|
| Player | Player |
| Pickup | Pickup |
| bool | WasThrown |

**Events.Player.DroppingNothing**

| Type | Member   |
| --- |----------|
| Player | Player |

**Events.Player.PickingUpItem**

| Type | Member   |
| --- |----------|
| Player | Player |
| Pickup | Pickup |
| bool | IsAllowed |

**Events.Player.Handcuffing**

| Type | Member   |
| --- |----------|
| Player | Player |
| Player | Target |
| bool | IsAllowed |

**Events.Player.RemovingHandcuffs**

| Type | Member   |
| --- |----------|
| Player | Player |
| Player | Target |
| bool | IsAllowed |

**Events.Player.IntercomSpeaking**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |

**Events.Player.Shot**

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

**Events.Player.Shooting**

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| ShotMessage | ShotMessage |
| uint | TargetNetId |
| bool | IsAllowed |


**Events.Player.EnteringPocketDimension**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |
| Player | Scp106 |

**Events.Player.EscapingPocketDimension**

| Type | Member   |
| --- |----------|
| Player | Player |
| Vector3 | TeleportPosition |
| bool | IsAllowed |

**Events.Player.FailingEscapePocketDimension**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |
| PocketDimensionTeleport | Teleporter |

**Events.Player.EnteringKillerCollision**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |

**Events.Player.ReloadingWeapon**

| Type | Member   |
| --- |----------|
| Player | Player |
| Firearm | Firearm |
| Item | Item |
| bool | IsAllowed |

**Events.Player.Spawning**

| Type | Member   |
| --- |----------|
| Player | Player |
| Role | OldRole |
| Vector3 | Position |
| float | HorizontalRotation |

**Events.Player.Spawned**

| Type | Member   |
| --- |----------|
| Player | Player |
| Role | OldRole |
| SpawnReason | Reason |
| RoleSpawnFlags | SpawnFlags |

**Events.Player.ChangedItem**

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| Item | OldItem |

**Events.Player.ChangingItem**

| Type | Member   |
| --- |----------|
| Player | Player |
| Item | Item |
| bool | IsAllowed |

**Events.Player.ChangingGroup**

| Type | Member   |
| --- |----------|
| Player | Player |
| UserGroup | NewGroup |
| bool | IsAllowed |

**Events.Player.InteractingDoor**

| Type | Member   |
| --- |----------|
| Player | Player |
| Door | Door |
| bool | IsAllowed |

**Events.Player.InteractingElevator**

| Type | Member   |
| --- |----------|
| Player | Player |
| ElevatorChamber | Elevator |
| Lift | Lift |
| bool | IsAllowed |

**Events.Player.InteractingLocker**

| Type | Member   |
| --- |----------|
| Player | Player |
| Locker | Locker |
| LockerChamber | Chamber |
| byte | ChamberId |
| bool | IsAllowed |


**Events.Player.TriggeringTesla**

| Type | Member   |
| --- |----------|
| Player | Player |
| TeslaGate | Tesla |
| bool | IsInHurtingRange |
| bool | IsTriggerable |
| bool | IsInIdleRange |
| bool | IsAllowed |
| bool | DisableTesla |

**Events.Player.UnlockingGenerator**

**Events.Player.OpeningGenerator**

**Events.Player.ClosingGenerator**

**Events.Player.ActivatingGenerator**

**Events.Player.StoppingGenerator**

**Events.Player.ReceivingEffect**

**Events.Player.IssuingMute**

**Events.Player.RevokingMute**

**Events.Player.UsingRadioBattery**

**Events.Player.ChangingRadioPreset**

**Events.Player.UsingMicroHIDEnergy**

**Events.Player.DroppingAmmo**

**Events.Player.DroppedAmmo**

**Events.Player.InteractingShootingTarget**

**Events.Player.DamagingShootingTarget**

**Events.Player.FlippingCoin**

**Events.Player.TogglingFlashlight**

**Events.Player.UnloadingWeapon**

**Events.Player.AimingDownSight**

**Events.Player.TogglingWeaponFlashlight**

**Events.Player.DryfiringWeapon**

**Events.Player.VoiceChatting**

**Events.Player.MakingNoise**

**Events.Player.Jumping**

**Events.Player.Landing**

**Events.Player.Transmitting**

**Events.Player.ChangingMoveState**

**Events.Player.ChangingSpectatedPlayer**

**Events.Player.TogglingNoClip**

**Events.Player.TogglingOverwatch**

**Events.Player.TogglingRadio**

**Events.Player.SearchingPickup**

**Events.Player.SendingAdminChatMessage**

**Events.Player.PlayerDamageWindow**

**Events.Player.DamagingDoor**

**Events.Player.ItemAdded**

**Events.Player.ItemRemoved**

**Events.Player.KillingPlayer**

**Events.Player.EnteringEnvironmentalHazard**

**Events.Player.StayingOnEnvironmentalHazard**

**Events.Player.ExitingEnvironmentalHazard**

**Events.Player.ChangingNickname**

---

## Scp049 (Doctor)

**Events.Scp049.FinishingRecall**

**Events.Scp049.StartingRecall**

**Events.Scp049.ActivatingSense**

**Events.Scp049.SendingCall**

**Events.Scp049.Attacking**

---

## Scp0492 (Zombie)

**Events.Scp0492.TriggeringBloodlust**

**Events.Scp0492.ConsumedCorpse**

**Events.Scp0492.ConsumingCorpse**

---

## Scp079 (Computer/Camera)

**Events.Scp079.ChangingCamera**

**Events.Scp079.GainingExperience**

**Events.Scp079.GainingLevel**

**Events.Scp079.InteractingTesla**

**Events.Scp079.TriggeringDoor**

**Events.Scp079.ElevatorTeleporting**

**Events.Scp079.LockingDown**

**Events.Scp079.ChangingSpeakerStatus**

**Events.Scp079.Recontained**

**Events.Scp079.Pinging**

**Events.Scp079.RoomBlackout**

**Events.Scp079.ZoneBlackout**

---

## Scp096 (ShyGuy)

**Events.Scp096.Enraging**

**Events.Scp096.CalmingDown**

**Events.Scp096.AddingTarget**

**Events.Scp096.StartPryingGate**

**Events.Scp096.Charging**

**Events.Scp096.TryingNotToCry**

---

## Scp106 (Larry/OldMan)

**Attacking**

**Teleporting**

**Stalking**

**ExitStalking**

---

## Scp173 (Peanut)

**Blinking**

**BlinkingRequest**

**PlacingTantrum**

**UsingBreakneckSpeeds**

---
## Scp244 (Vase)

**UsingScp244**

| Type | Member   |
| --- |----------|
| Player | Player |
| bool | IsAllowed |
| Scp244 | Scp244 |

**DamagingScp244**

| Type | Member   |
| --- |----------|
| Scp244Pickup | Pickup |
| DamageHandler | Handler |
| bool | IsAllowed |

**OpeningScp244**

| Type | Member   |
| --- |----------|
| Scp244Pickup | Pickup |
| bool | IsAllowed |

---

## Scp330 (Candy)

**InteractingScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| CandyKindID | Candy |
| bool | IsAllowed |
| int | UsageCount |
| bool | ShouldSever |

**DroppingScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| CandyKindID | Candy |
| bool | IsAllowed |
| Scp330 | Scp330 |

**EatingScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| ICandy | Candy |
| bool | IsAllowed |

**EatenScp330**

| Type | Member   |
| --- |----------|
| Player | Player |
| ICandy | Candy |

---

## Scp914

**UpgradingPickup**

**UpgradingInventoryItem**

**UpgradingPlayer**

**Activating**

---

## Scp939 (Dog)

**ChangingFocus**

**Lunging**

**PlacingAmnesticCloud**

**PlayingVoice**

**SavingVoice**

**PlayingSound**

**Clawed**

**ValidatingVisibility**

---

## Scp3114 (Skeleton)

**Disguising**

**Disguised**

**TryUseBody**

**Revealed**

**Revealing**

**VoiceLines**

---

## Server

**WaitingForPlayers**

**RoundStarted**

**EndingRound**

**RoundEnded**

**RestartingRound**

**ReportingCheater**

**RespawningTeam**

**AddingUnitName**

**LocalReporting**

**ChoosingStartTeamQueue**

**ReloadedConfigs**

**ReloadedTranslations**

**ReloadedGameplay**

**ReloadedRA**

**ReloadedPlugins**

**ReloadedPermissions**

---

## Warhead

**Stopping**

**Starting**

**ChangingLeverStatus**

**Detonated**

**Detonating**
