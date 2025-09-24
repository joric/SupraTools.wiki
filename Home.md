Welcome to the SupraTools wiki! Also see [Supraworld Interactve Map](https://github.com/joric/supraworld/wiki/) wiki.

* Nexus Mods: https://www.nexusmods.com/supraworld/mods/1/
* Releases: https://github.com/joric/SupraTools/releases/
* Repository: https://github.com/joric/SupraTools/

## Installation

* Download latest experimental UE4SS-RE from [UE4SS-RE releases](https://github.com/UE4SS-RE/RE-UE4SS/releases) (latest tested build is [UE4SS_v3.0.1-526-g0967ff5.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/UE4SS_v3.0.1-526-g0967ff5.zip)).
* Copy `ue4ss` folder and `dwmapi.dll` to `Binaries/Win64` (next to Win64 shipping exe).
* Copy files from the [releases](https://github.com/joric/SupraTools/releases) or [repository](https://github.com/joric/SupraTools) to `ue4ss/Mods/SupraTools` (e.g. `ue4ss/Mods/SupraTools/Scripts/main.lua`).
* Optionally, edit engine version in `ue4ss/UE4SS-settings.ini` for UE 5.6.1+ games (Supraworld 7708+), e.g:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 6
```

* Run the game.
* Check `ue4ss/UE4SS.log` for issues.

Experimental UE4SS-RE works for UE4 games as well. Actually, most of the scripts work with other Supra games: [Supraworld](https://store.steampowered.com/app/1869290/Supraworld/), [Supraland](https://store.steampowered.com/app/813630/Supraland/), [Supraland Crash](https://store.steampowered.com/app/1093730/Supraland_Crash/) and [Supraland: Six Inches Under](https://store.steampowered.com/app/1522870/Supraland_Six_Inches_Under/) (just leave the engine version blank for autodetect).

## Scripts

UE4SS enables in-game console (~), but the standard console cheats, such as `fly` and `ghost` usually don't work and `toggledebugcamera` doesn't untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)), so you need [Scripts](https://github.com/joric/SupraTools/tree/main/Scripts) (they are included in this mod).

Script | Shortcut | Version | Comment
:--|:--:|:--:|:--
[FastTravel.lua] | F | 1.0.0 | Fast Travel (teleport to mouse location on the game map)
[SuitRefill.lua] | Alt+R | 1.0.0 | Sponge Suit Refill (first fill must be manual)
[DebugCamera.lua] | MMB | 1.0.0 | toggles Debug Camera mode, LMB to teleport player to mouse target
[RemoteControl.lua] | RMB | 1.0.0 | Remote Control (unlocks closed doors, opens boxes, etc.)
[SpawnThings.lua] | Ctrl+RMB | 1.0.0 | Spawns things at cursor. Use console, e.g. `summon ButtonBattery_C`.
[UnblockEA.lua] | None | 1.0.0 | Unblocks Early Access walls on load (sets wall collision to false)
[GameSettings.lua] | None | 1.0.1 | Adds console commands such as `gravity`, `speed`, etc.
[GrabObject.lua] | G | 1.0.1 | Grabs objects (eggs, hats, magnets) from distance. Sometimes grabs statics.
[AutoCollect.lua] | Alt+C | 1.0.1 | Picks up all coins and tries to collects all secrets on the map automatically.
[GrantAbilities.lua] | Alt+G | 1.0.1 | Grants all abilities (also adds console `grant`/`revoke`, e.g. `grant shield`)
[GameStats.lua] | Alt+Z | 1.0.1 | Tries to add in-game UI, fails miserably (hangs on SetText).
[SkipCutscenes.lua] | Alt+X | 1.0.1 | Stops cinematics and removes cutscene trigger volumes (may break game)

[FastTravel.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/FastTravel.lua
[SuitRefill.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/SuitRefill.lua
[DebugCamera.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/DebugCamera.lua
[SpawnThings.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/SpawnThings.lua
[RemoteControl.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/RemoteControl.lua
[UnblockEA.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/UnblockEA.lua
[GrabObject.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/GrabObject.lua
[GameStats.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/GameStats.lua
[AutoCollect.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/AutoCollect.lua
[SkipCutscenes.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/SkipCutscenes.lua
[GrantAbilities.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/GrantAbilities.lua
[GameSettings.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/GameSettings.lua

Some scripts may be unpublished, use repository for the latest version.

Shortcuts are subject to change, I'm leaning towards using a single "C" for noclip mode and maybe combining "G" (grabbing objects) with remote control. The issue is they interfere with typing in console, have to find a way to detect is game console is currently open.

## Abilities

There are few abilities that have shop item interface and can be summoned in the console, e.g `summon ShopItem_PlayerMap_C`, `summon ShopItem_SpongeSuit_C` and `summon ShopItem_SolverGuidePage_C`. Other abilities don't have shopitem instances.

* The Spark ability ("Use pointy metal ends to zap through them."), tagged in one secret area and in the room with corks (someone zaps through the wall after the dialogue) doesn't seem implemented in 7925, there is no IA (input actions) for it.
* MindVision ability can be obtained from the egg in the vacuum machine (using cheat engine flying mode), but it doesn't do much, it just of puts the player in a selected pawn that doesn't move (hold E to apply).
* MindPosession (upgrade to MindVision that adds controls) is unfinished and permanently breaks your controls, so I commented it out. There's a hidden egg with MindPosession but it just appears empty if you call SetExists on it.
* Force Cube is legacy ability, so it cannot be granted with Lyra. You can get the force cube in the very beginning, if you teleport outside of the cutscene triggering volume. You can also summon it with `summon ForceCube_C`.

Abilities may need save reload to apply. `Inventory_ThoughtReading_C` does not appear in search but you can just get the egg.

<details>
<summary>Full list of Abilities (Supraworld, build 7925)</summary>

```txt
Supraworld/Abilities/AbilityScreen/Inventory_AbilityScreen.Inventory_AbilityScreen_C
Supraworld/Abilities/BlowGun/Core/Abilities_BlowGun_Inventory.Abilities_BlowGun_Inventory_C
Supraworld/Abilities/BlowGun/Core/Inventory_BlowGun.Inventory_BlowGun_C
Supraworld/Abilities/BlowGun/Upgrades/Cooldown/Inventory_BlowgunCooldown.Inventory_BlowgunCooldown_C
Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTime0.Inventory_BlowgunBlowTime0_C
Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTime1.Inventory_BlowgunBlowTime1_C
Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTime2.Inventory_BlowgunBlowTime2_C
Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTimeUnlimited.Inventory_BlowgunBlowTimeUnlimited_C
Supraworld/Abilities/Camera/Inventory_Camera.Inventory_Camera_C
Supraworld/Abilities/Crouch/Inventory_Crouch.Inventory_Crouch_C
Supraworld/Abilities/Dash/Inventory_Dash.Inventory_Dash_C
Supraworld/Abilities/Dash/Upgrades/Burst/Inventory_DashBurstDamage.Inventory_DashBurstDamage_C
Supraworld/Abilities/Dash/Upgrades/Burst/Inventory_DashBurstRange.Inventory_DashBurstRange_C
Supraworld/Abilities/Dash/Upgrades/Cooldown/Inventory_DashCooldown.Inventory_DashCooldown_C
Supraworld/Abilities/Dash/Upgrades/CritChance/Inventory_DashCritChance.Inventory_DashCritChance_C
Supraworld/Abilities/Dash/Upgrades/Damage/Inventory_DashDamage.Inventory_DashDamage_C
Supraworld/Abilities/EggOpener/Inventory_BuyEggOpener.Inventory_BuyEggOpener_C
Supraworld/Abilities/Ghost/Inventory_ThirdEye.Inventory_ThirdEye_C
Supraworld/Abilities/Health/Inventory_HealthQuarter.Inventory_HealthQuarter_C
Supraworld/Abilities/Jump/JumpHeight/Inventory_JumpHeightDouble.Inventory_JumpHeightDouble_C
Supraworld/Abilities/Jump/Jumps/Inventory_Jump.Inventory_Jump_C
Supraworld/Abilities/LaserWalk/Inventory_LaserWalk.Inventory_LaserWalk_C
Supraworld/Abilities/LootPickups/Inventory_SolversGuidePage.Inventory_SolversGuidePage_C
Supraworld/Abilities/LootPickups/Coins/Inventory_Coin.Inventory_Coin_C
Supraworld/Abilities/LootPickups/Coins/Inventory_Coin10.Inventory_Coin10_C
Supraworld/Abilities/LootPickups/Coins/Inventory_Coin3.Inventory_Coin3_C
Supraworld/Abilities/LootPickups/Coins/Inventory_Coin5.Inventory_Coin5_C
Supraworld/Abilities/MindControl/Inventory_MindControl.Inventory_MindControl_C
Supraworld/Abilities/MindVision/Inventory_MindVision.Inventory_MindVision_C
Supraworld/Abilities/PlayerMap/Inventory_PlayerMap.Inventory_PlayerMap_C
Supraworld/Abilities/RUN/Inventory_Run.Inventory_Run_C
Supraworld/Abilities/Shield/Inventory_Shield.Inventory_Shield_C
Supraworld/Abilities/Shield/Inventory_ShieldDown.Inventory_ShieldDown_C
Supraworld/Abilities/Shield/Inventory_ShieldUp.Inventory_ShieldUp_C
Supraworld/Abilities/SmellImmunity/Inventory_SmellImmunity.Inventory_SmellImmunity_C
Supraworld/Abilities/SolversGuide/Inventory_SolversGuide.Inventory_SolversGuide_C
Supraworld/Abilities/Spark/Inventory_Spark.Inventory_Spark_C
Supraworld/Abilities/SpongeSuit/Upgrades/Inventory_SpongeSuit.Inventory_SpongeSuit_C
Supraworld/Abilities/SpongeSuit/Upgrades/Inventory_SpongeSuitCapacity.Inventory_SpongeSuitCapacity_C
Supraworld/Abilities/Stationary/Inventory_Stationary.Inventory_Stationary_C
Supraworld/Abilities/Strength/Inventory_Strength.Inventory_Strength_C
Supraworld/Abilities/ThoughtReading/Inventory_ThoughtReading.Inventory_ThoughtReading_C
Supraworld/Abilities/Toothpick/Lyra/Abilities_Toothpick_Inventory.Abilities_Toothpick_Inventory_C
Supraworld/Abilities/Toothpick/Lyra/Inventory_Toothpick.Inventory_Toothpick_C
Supraworld/Abilities/Toothpick/Upgrades/Cooldown/Inventory_ToothpickCooldown.Inventory_ToothpickCooldown_C
Supraworld/Abilities/Toothpick/Upgrades/CritChance/Inventory_ToothpickCritChance.Inventory_ToothpickCritChance_C
Supraworld/Abilities/Toothpick/Upgrades/Damage/Inventory_ToothpickDamage.Inventory_ToothpickDamage_C
Supraworld/Abilities/Toothpick/Upgrades/Knockback/Inventory_ToothpickKnockback.Inventory_ToothpickKnockback_C
Supraworld/Abilities/Toothpick/Upgrades/Range/Inventory_ToothpickRange.Inventory_ToothpickRange_C
Supraworld/Abilities/Toothpick/Upgrades/ToothpickDart/Inventory_Toothpin_Dart.Inventory_Toothpin_Dart_C
Supraworld/Abilities/Toothpick/Upgrades/ToothpickWedge/Inventory_Toothpin.Inventory_Toothpin_C
Supraworld/Abilities/Walk/Inventory_Walk.Inventory_Walk_C
```

</details>


## Suit Refill

Apparently, the amount of liquid is stored in double, as 3FF0 is high 16 bits of double 1.0. Addresses may vary.

<details>
<summary>Cheat Engine, search for 2 bytes, 3FF0 and 0 repeatedly. Freeze the value at 3FF0 (means sponge suit is full).</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<CheatTable CheatEngineTableVersion="46">
  <CheatEntries>
    <CheatEntry>
      <ID>0</ID>
      <Description>"Infinite Suit"</Description>
      <ShowAsHex>1</ShowAsHex>
      <VariableType>2 Bytes</VariableType>
      <Address>1DC71BDE6EE</Address>
    </CheatEntry>
  </CheatEntries>
  <UserdefinedSymbols/>
</CheatTable>
```
</details>

Using UE4SS scripting to refill `Equippable_SpongeSuit_C` is much easier, you just call an API function on "R".

If you don't have a suit you can spawn it in UE4SS game console (~) with `summon Shopitem_SpongeSuit_C`.

You can dump all API functions using UE4SS GUI console (`Generate Lua Types` in the `Dumpers` tab).

## Pictures

<details>
<summary>Shield ability</summary>

![shield](https://github.com/user-attachments/assets/3b880085-c9d8-4086-a5bb-6c5d8bf84c8f)

</details>

<details>
<summary>Abilities</summary>

![abilities](https://github.com/user-attachments/assets/3fa23e33-56d7-4b79-a18c-a23d5f4267e9)

</details>

<details>
<summary>Fast Travel</summary>

https://github.com/user-attachments/assets/048e6266-74bb-40d1-a8b3-d3fbe9c04d60

</details>

<details>
<summary>Spawn Things</summary>

![supraworld_spawning](https://github.com/user-attachments/assets/7c1f15ff-3b41-49fb-aa31-4d62e2fcbdf4)

</details>

## Development

* Enable EU4SS GUI with `GuiConsoleEnabled = 1`, `GuiConsoleVisible = 1`, `bUseUObjectArrayCache = true` (for `Live View`).
* Export the game resources with [FModel](https://fmodel.app/) (you can generate mapping file from UE4SS `Dampers` - `Generate .usmap file`).
* Optionally, dump the full list of objects to `ue4ss/UE4SS_ObjectDump.txt` with `Console` - `Dump Objects and Properties`.
* Export Lua bindings with `Dumpers` - `Generate Lua Types` (saves properties and API calls in `ue4ss/Mods/shared/types`)
* You can call functions from GUI console, by getting the name with F3 (LineTraceMod) and searching the object name.
* Study UE4SS documentation in https://docs.ue4ss.com/index.html, it really helps.
* Debug camera `FindFirstOf("DebugCameraController")` needs valid (reapplied) `CheatManager` to untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)).
* Console teleport `DebugCameraController.CheatManager:Teleport()` works, but cannot teleport through the walls.
* The `K2_TeleportTo` function is unsafe, has to be guarded with `ExecuteInGameThread` and `ExecuteWithDelay`.
* Avoid `FindFirstOf("Character")` for getting a player, because it's also a newly-created enemy in the fight scenes.

## Console Commands

UE4SS adds some working console commands to the game console enabled by <kbd>~</kbd> or <kbd>F10</kbd> (standard `ConsoleCommandsMod`).

* You can dump object properties in game console as `dump_object PlayerMapActor_C`.
* Use `summon` to spawn assets at player location, e.g. `summon ShopItem_SpogeSuit_C`.
* Use `teleport` to teleport to cursor in debug camera mode (uses navigation mesh).
* Use `set` to set object properties (example pending).

## References

### Related Projects

* https://github.com/joric/supraworld Supraworld Interactive Map
* https://github.com/w1zlm/supraworld-mods BP Mod for Supraworld with in-game controls
* https://github.com/Lpsd/FastTravelAnywhere FastTravelAnywhere Mod for Stalker 2

### UE4SS

* https://discord.gg/TBu8mh2UHA UE4SS Discord (read [Making a BP mod discussion](https://discord.com/channels/1148976194050605066/1148978383867351050/1408684105704542270) there)
* https://github.com/UE4SS-RE/RE-UE4SS/pull/972 Added UE4SS support for UE 5.6 (2025-08-22)
* https://github.com/UE4SS-RE/RE-UE4SS/issues/514 toggledebugcamera not "untoggling"
* https://pwmodding.wiki/docs/category/lua-modding Palworld modding wiki
* https://modding.wiki/en/hogwartslegacy/developers/luaexamples Hogwarts Legacy modding examples

### Cheat Engine

* https://www.unknowncheats.me/forum/cheat-engine-tables/713909-supraworld.html Supraworld Cheat Engine table
* https://fearlessrevolution.com/viewtopic.php?f=4&t=36405 Supraworld Cheat Engine table (flight mode)

### Other

* https://opm.fransbouma.com/uuuv5.htm Universal Unreal Engine 5 Unlocker (has free camera but teleport doesn't work)
* https://www.wemod.com/cheats/supraworld-trainers WeMod Supraworld cheats
* https://github.com/Nexus-Mods/Vortex/wiki/MODDINGWIKI-Developers-General-Packaging-an-extension
* https://github.com/Dmgvol/UE_Modding
