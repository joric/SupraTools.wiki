Welcome to the SupraTools wiki! Also see my [Supraworld](https://github.com/joric/supraworld/wiki/) wiki and [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI/wiki) wiki.

## Installation

### Manual

* Download latest UE4SS-RE from [UE4SS-RE experimental releases](https://github.com/UE4SS-RE/RE-UE4SS/releases) (latest tested is [UE4SS_v3.0.1-599-g1a6cdbc.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/UE4SS_v3.0.1-599-g1a6cdbc.zip)).
* Copy `ue4ss` folder and `dwmapi.dll` to `Binaries/Win64` (next to Win64 shipping exe).
* Copy files from the [repository](https://github.com/joric/SupraTools) to `ue4ss/Mods/SupraTools` (e.g. `ue4ss/Mods/SupraTools/Scripts/main.lua`).
* Edit engine version in `ue4ss/UE4SS-settings.ini` for UE 5.6.1+ games (Supraworld 7708+), e.g:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 6
```

* Run the game.
* Check `ue4ss/UE4SS.log` for issues.

Experimental UE4SS-RE works for UE4 games as well. Actually, most of the scripts work with other Supra games: [Supraworld](https://store.steampowered.com/app/1869290/Supraworld/), [Supraland](https://store.steampowered.com/app/813630/Supraland/), [Supraland Crash](https://store.steampowered.com/app/1093730/Supraland_Crash/) and [Supraland: Six Inches Under](https://store.steampowered.com/app/1522870/Supraland_Six_Inches_Under/) (just leave the engine version blank for autodetect).

### Vortex

This may be VERY outdated at the moment, as I'm waiting for the game update and working on a game extension.

Game extension is pending ([#18426](https://github.com/Nexus-Mods/Vortex/issues/18426)), you can download files manualy and drop them into [Vortex](https://www.nexusmods.com/about/vortex), it's the easiest way.

* https://www.nexusmods.com/site/mods/1461 (Supraworld extension, download and drop into Vortex Extensions tab)
* https://www.nexusmods.com/supraworld/mods/1 (SupraTools, download and drop into Vortex Mods tab)
* https://www.nexusmods.com/supraworld/mods/2 (UE4SS, download and drop into Vortex Mods tab)

## Development

* Enable EU4SS GUI with `GuiConsoleEnabled = 1`, `GuiConsoleVisible = 1`. You can use Ctrl+O to toggle console.
* Set `bUseUObjectArrayCache = true` to enable the `Live View` tab, so you could search for objects and call API functions.
* **Export game API functions** with `Dumpers` - `Generate Lua Types` (dumps in `ue4ss/Mods/shared/types` to study).
* Export game resources with [FModel](https://fmodel.app/) (you can generate mapping file from UE4SS `Dampers` - `Generate .usmap file`).
* Optionally, dump the full list of objects to `ue4ss/UE4SS_ObjectDump.txt` with `Console` - `Dump Objects and Properties`.
* Study UE4SS experimental release documentation, https://docs.ue4ss.com/dev/index.html, it really helps.

## Shortcuts

Shortcuts are subject to change, I'm leaning towards using a single "C" for noclip mode and maybe combining "G" (grabbing objects) with remote control. Keys without modifiers affect typing in console, need a way to detect is game console is open.

Script | Shortcut | Comment
:--|:--:|:--
[FastTravel.lua] | F | Fast Travel (teleport to mouse location on the game map)
[SuitRefill.lua] | Alt+F | Sponge Suit Refill (first fill is manual). Also Ctrl+F. Formerly Alt+R.
[DebugCamera.lua] | MMB | Toggles Debug Camera mode, LMB to teleport player to mouse target
[RemoteControl.lua] | Alt+RMB | **Migrating to Alt+E.** Remote Control (unlocks doors, opens boxes, etc. from distance)
[SpawnThings.lua] | Ctrl+LMB | Spawns things at cursor. Supports Alt+Z/X/C/V. Alt+Shift+R to rotate. **Alt+Z to Undo.**
[UnblockEA.lua] | None | Unblocks Early Access walls on load (sets wall collision to false)
[GameSettings.lua] | ~ | Adds console commands such as `gravity`, `speed`, etc.
[GrabObject.lua] | Alt+G | Grabs objects (eggs, hats, magnets) from distance. Sometimes grabs statics.
[SkipCutscenes.lua] | Alt+U | (Unskippable) Stops cutscenes, removes triggers (may break the game sequence)
[GameStats.lua] | Alt+O | (Objectives) Tries to add in-game UI, needs FText AOB (FText is not supported for 5.6).
[AutoCollect.lua] | Alt+P | (Pickup) Picks up all coins and tries to collects all secrets on the map automatically.
[Minimap.lua] | Alt+M | (Since 1.0.3) Shows secret locations/items. Updates in realtime. Works for all games.
[PlayerProperties.lua] | ~ | (Supraland only) Adds `poke` command to console, e.g. `poke Happy? true`.
[Inventory.lua] | ~ | Grant/Deploy substitute. Uses `add/drop` commands, type `add` or `list` to list items.

Obsolete scripts (removed in 1.0.3). All inventory-related stuff moved to [Inventory.lua] (add/drop commands).

Script | Shortcut | Comment
:--|:--:|:--
[GrantAbilities.lua] | Alt+I | (Inventory) Grants all abilities, adds `grant`/`revoke`, e.g. `grant shield`.
[DeployItems.lua] | ~ | (Supraland only) Adds `deploy` command and item aliases, e.g. `deploy shell`.

Ctrl+R is usually reserved for scripts reloading. Newest functionality may be unpublished, use repository for the latest version.

To search objects by name in GUI console, set `bUseUObjectArrayCache = true` in `UE4SS-settings.ini`. To show GUI console use "Ctrl+O" or `GuiConsoleEnabled = 1` and `GuiConsoleVisible = 1`.

## Debug Camera

Toggles debug camera on middle click, teleports on left click, fly speed on scroll wheel. Uses built-in UE `toggledebugcamera` (rather, `enabledebugcamera` / `disablebugcamera`) cheat via UE4SS cheat manager. I've made a little patch that allows the camera to untoggle (see [#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)). 

It's still crashes pretty consistently on teleporting. [FastTravelAnywhere](https://github.com/Lpsd/FastTravelAnywhere) Stalker 2 mod uses the same guarding schema, a delay and a game thread wrapper, somehow it helps, but it's not a 100% reliable. Later UE4SS versions seem to be more stable, at least on reloading the scripts.

I could try debugging it but it doesn't always save a crash dump. The idea is to look at the local/auto variables in VS at different functions in the call stack and see if it makes sense. The UE4SS Unreal submodule is open source, but the game is not. Probably it's possible to generate a game PDB with [binfold](https://github.com/trumank/binfold), I'll check it out later.

Beware of breaking changes in UE4SS, such as [#1047](https://github.com/UE4SS-RE/RE-UE4SS/pull/1047) and [#1050](https://github.com/UE4SS-RE/RE-UE4SS/pull/1050).

## Inventory

Replaces grant/revoke grammar with add/drop. Latest [inventory.lua] can spawn chips and eggs (chip/egg commands).

* Set eggs/chips as `egg.InventoryItem = getSoftClassPtr(Inventory_Path)`, `chip.GrantInventoryItems = {Inventory_Obj}`.
* Spawn Supraland chests with coins using `chest.Spawnthing = FindFirstOf("Coin_C")`.

![spawn_chip](https://github.com/user-attachments/assets/33125ed5-9d71-48af-86b7-71c32bfce9a4)

## Fast Travel

Open map, select location, press F. Type `summon ShopItem_PlayerMap_C` in the console if you don't have a map.


https://github.com/user-attachments/assets/048e6266-74bb-40d1-a8b3-d3fbe9c04d60

## Spawn Things

Version 1.0.2+ introduces level editor. Use Alt+Z/X/C/V to undo/cut/copy/paste stuff, Alt+R to rotate. Future updates possibly will use Alt+W/A/S/D to move stuff. All actions are saved to a text file in the documents directory, you may delete or edit this file in case of issues. 

The things save to `%LOCALAPPDATA%/<GameName>/SpawnThings.txt"` and spawn on start. Press "Alt+Z" repeatedly to clear the file.

```txt
hide|/Supraworld/Maps/Supraworld.Supraworld:PersistentLevel.DoorPiston_C_UAID_7085C2B20F0ED2D300_1834145250
spawn|HealthDispenser_C|6438.330897,1207.239025,320.682895;0.000000,-89.999999,0.000000;1.000000,1.000000,1.000000
spawn|PressurePlate_C|7874.755105,729.017278,320.673916;0.000000,-101.250002,0.000000;2.000000,2.000000,2.000000
spawn|Spruce1|5863.685896,551.726929,320.690541;0.000000,30.937500,0.000000;1.000000,1.000000,1.000000
rotate|SpawnedThings_0001|90.000000
```

Available actions are `spawn|name|loc;rot;scale` (Alt+V), `rotate|name|yaw` (Alt+R), and `hide|name` (Alt+X) more TBD.

* Also you can copy/paste stuff using mouse keys: Alt+RMB - copy, Alt+LMB - paste (useful in Debug Camera).

You can't copy objects that don't have line trace collision, but you may edit the file (careful with size):

```txt
spawn|SecretVolume_C|0,0,0;0,0,0;15,15,15
spawn|LiquidVolume_C|0,0,0;0,0,0;1,1,1
```

Puzzle clouds (`PuzzleCloud_C`) wobble after `actor:CloudAppear()`, don't know how to fix just yet.

Use `reload` command in the game console to reload things (currently in repository only).

## Grant Abilities

There are few abilities that have shop item interface and can be spawned in game console, e.g `summon ShopItem_PlayerMap_C`.

* Spark ability ("Use pointy metal ends to zap through them."), doesn't seem implemented in 7925.
* Mind Vision ability can be obtained from the egg in the vacuum machine, you can look through eyes of the possessed pawn.
* Mind Posession (upgrade to MindVision that adds controls) doesn't untoggle, so I commented it out. There's MindPosession egg with but it's empty.
* Force Cube is legacy ability, so it cannot be granted with Lyra. You can summon it with `summon ForceCube_C`.
* Some abilities stack, e.g. `Inventory_JumpHeightDouble_C`, or `Inventory_Dash_C` (you can have infinite dashes).

Shop items available for `summon` in game console (other abilities are probably constructed):

```
ShopItem_BuyEggOpener_C
ShopItem_HealthQuarter_C
ShopItem_SolverGuidePage_C
ShopItem_PlayerMap_C
ShopItem_SpongeSuit_C
ShopItem_SpongeSuitCapacity_C # does not spawn
ShopItem_FlyingToTarget_C # does not spawn
ShopItem_ShopBigHeart_C
```

* The mods adds `grant <ability>` and `revoke <ability>` commands. You can search for anything with `find <words>`.
* Type `grant` or `revoke` and press Enter in game console to show available short names to grant/revoke.

```
Supraworld uses Lyra ability system. There are inventory manager and equipment manager.
Inventory item displays in your menu, it applies on restart, but in runtime you also need an equipment item.
If someone tells me out how to construct shopitems or use an unified API call that'd be swell.
You can use grant console command to grant inventory/equipment by full path.
```

Notable abilites are `Inventory_Dash_C` (you may have infinite dashes) and `Inventory_BlowgunBlowTimeUnlimited_C`.

You can use full paths, e.g. `grant /Supraworld/Abilities/Shield/Equipment_Shield.Equipment_Shield_C`.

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

Using UE4SS scripting to refill `Equippable_SpongeSuit_C` is much easier, you just call an API function.

If you don't have a suit you can spawn it in UE4SS game console (~) with `summon Shopitem_SpongeSuit_C`.

You can dump all API functions using UE4SS GUI console (`Generate Lua Types` in the `Dumpers` tab).

## Game Stats

Adds widgets to screen. Currently there is no UE5.4+ FText signature built in UE4SS so you have to create a file `ue4ss/UE4SS_Signatures/FText_Constructor.lua` with this content (e.g. see [Deadly Days Roadtrip](https://github.com/UE4SS-RE/RE-UE4SS/blob/main/assets/CustomGameConfigs/Deadly%20Days%20Roadtrip/UE4SS_Signatures/FText_Constructor.lua)):

```lua
function Register()
    return "40 53 57 48 83 EC 38 48 89 6C 24 ?? 48 8B FA 48 89 74 24 ?? 48 8B D9 33 F6 4C 89 74 24 30 ?? ?? ?? ?? ?? ?? ?? ?? 7F ?? E8 ?? ?? 00 00 48 8B F0"
end

function OnMatchFound(MatchAddress)
    return MatchAddress
end
```

Without that `FText()` constructor just crashes, it cannot be guarded or anything so I check for this file and UE version.

* Read this on how to add custom AOB https://docs.ue4ss.com/guides/fixing-compatibility-problems.html

Adding game completion stats to screen is one of the most wanted features. Press Alt+O to toggle stats.

![Untitled](https://github.com/user-attachments/assets/b34a51db-69ad-4789-bba2-3b70233e52e8)

## Minimap

Added in 1.0.3. Toggles on Alt+M. Works in all games.

![photo_2025-10-13_12-49-44](https://github.com/user-attachments/assets/a7ec406a-82b3-49b1-8112-67c4736ea775)

Later minimap version uses a rotating canvas (Supraworld HDR images are not transparent). Use Ctrl+Alt+M to cycle positions.

![Screenshot 2025-10-17 153610](https://github.com/user-attachments/assets/b9e6981a-3227-4485-9a43-94351a20a184)

## Pictures

<details>
<summary>Pictures (click to expand)</summary>

![shield](https://github.com/user-attachments/assets/3b880085-c9d8-4086-a5bb-6c5d8bf84c8f)
<br>_Shield ability_

![abilities](https://github.com/user-attachments/assets/3fa23e33-56d7-4b79-a18c-a23d5f4267e9)
<br>_Abilities menu_

![supraworld_spawning](https://github.com/user-attachments/assets/7c1f15ff-3b41-49fb-aa31-4d62e2fcbdf4)
<br>_Spawn Things_

![level-editor](https://github.com/user-attachments/assets/e0b1da88-3723-459a-a98f-78a26fd6e21d)
<br>_Level Editor_

![player properties](https://github.com/user-attachments/assets/8f0443fb-db04-41e0-8daa-79d3b4952a67)
<br>_Player Properties_

![deploy items](https://github.com/user-attachments/assets/ae1a5115-781b-4b4c-8f2f-5402dd6c318a)
<br>_Deploy Items_

</details>

## Scripting

* Debug camera `FindFirstOf("DebugCameraController")` needs valid (reapplied) `CheatManager` to untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)).
* Console teleport `DebugCameraController.CheatManager:Teleport()` works, but cannot teleport through the walls.
* The `K2_TeleportTo` function is unsafe, has to be guarded with `ExecuteInGameThread` and `ExecuteWithDelay`.
* Avoid `FindFirstOf("Character")` for getting a player, because it's also a newly-created enemy in the fight scenes.
* Use `actor:GetFName():ToString()` to get a short name ([#1030](https://github.com/UE4SS-RE/RE-UE4SS/issues/1030)).

## Console Commands

UE4SS enables in-game console (~), but the standard console cheats, such as `fly` and `ghost` usually don't work and `toggledebugcamera` doesn't untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)), that's why you need scripts included in this mod. Built-in commands are:

* You can dump object properties in game console as `dump_object PlayerMapActor_C`.
* Use `summon` to spawn assets at player location, e.g. `summon ShopItem_SpogeSuit_C`.
* Use `teleport` to teleport to cursor in debug camera mode (uses navigation mesh).
* Use `set` to set object properties, e.g. `set FirstPersonCharacter_C_2147479994 Happy? true`.

## Lists

<details>
<summary>Full list of inventory (click to expand)</summary>

You can find it in game console with `find inventory_ _c`.

```
/Supraworld/Abilities/AbilityScreen/Inventory_AbilityScreen.Inventory_AbilityScreen_C
/Supraworld/Abilities/BlowGun/Core/Inventory_BlowGun.Inventory_BlowGun_C
/Supraworld/Abilities/BlowGun/Upgrades/Cooldown/Inventory_BlowgunCooldown.Inventory_BlowgunCooldown_C
/Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTime0.Inventory_BlowgunBlowTime0_C
/Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTime1.Inventory_BlowgunBlowTime1_C
/Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTime2.Inventory_BlowgunBlowTime2_C
/Supraworld/Abilities/BlowGun/Upgrades/Time/Inventory_BlowgunBlowTimeUnlimited.Inventory_BlowgunBlowTimeUnlimited_C
/Supraworld/Abilities/Camera/Inventory_Camera.Inventory_Camera_C
/Supraworld/Abilities/Crouch/Inventory_Crouch.Inventory_Crouch_C
/Supraworld/Abilities/Dash/Inventory_Dash.Inventory_Dash_C
/Supraworld/Abilities/Dash/Upgrades/Burst/Inventory_DashBurstDamage.Inventory_DashBurstDamage_C
/Supraworld/Abilities/Dash/Upgrades/Burst/Inventory_DashBurstRange.Inventory_DashBurstRange_C
/Supraworld/Abilities/Dash/Upgrades/Cooldown/Inventory_DashCooldown.Inventory_DashCooldown_C
/Supraworld/Abilities/Dash/Upgrades/CritChance/Inventory_DashCritChance.Inventory_DashCritChance_C
/Supraworld/Abilities/Dash/Upgrades/Damage/Inventory_DashDamage.Inventory_DashDamage_C
/Supraworld/Abilities/EggOpener/Inventory_BuyEggOpener.Inventory_BuyEggOpener_C
/Supraworld/Abilities/Ghost/Inventory_ThirdEye.Inventory_ThirdEye_C
/Supraworld/Abilities/Health/Inventory_HealthQuarter.Inventory_HealthQuarter_C
/Supraworld/Abilities/Jump/JumpHeight/Inventory_JumpHeightDouble.Inventory_JumpHeightDouble_C
/Supraworld/Abilities/Jump/Jumps/Inventory_Jump.Inventory_Jump_C
/Supraworld/Abilities/LaserWalk/Inventory_LaserWalk.Inventory_LaserWalk_C
/Supraworld/Abilities/LootPickups/Coins/Inventory_Coin.Inventory_Coin_C
/Supraworld/Abilities/LootPickups/Coins/Inventory_Coin10.Inventory_Coin10_C
/Supraworld/Abilities/LootPickups/Coins/Inventory_Coin3.Inventory_Coin3_C
/Supraworld/Abilities/LootPickups/Coins/Inventory_Coin5.Inventory_Coin5_C
/Supraworld/Abilities/LootPickups/Inventory_SolversGuidePage.Inventory_SolversGuidePage_C
/Supraworld/Abilities/MindControl/Inventory_MindControl.Inventory_MindControl_C
/Supraworld/Abilities/MindVision/Inventory_MindVision.Inventory_MindVision_C
/Supraworld/Abilities/PlayerMap/Inventory_PlayerMap.Inventory_PlayerMap_C
/Supraworld/Abilities/Run/Inventory_Run.Inventory_Run_C
/Supraworld/Abilities/Shield/Inventory_Shield.Inventory_Shield_C
/Supraworld/Abilities/Shield/Inventory_ShieldDown.Inventory_ShieldDown_C
/Supraworld/Abilities/Shield/Inventory_ShieldUp.Inventory_ShieldUp_C
/Supraworld/Abilities/SmellImmunity/Inventory_SmellImmunity.Inventory_SmellImmunity_C
/Supraworld/Abilities/SolversGuide/Inventory_SolversGuide.Inventory_SolversGuide_C
/Supraworld/Abilities/Spark/Inventory_Spark.Inventory_Spark_C
/Supraworld/Abilities/SpongeSuit/Upgrades/Inventory_SpongeSuit.Inventory_SpongeSuit_C
/Supraworld/Abilities/SpongeSuit/Upgrades/Inventory_SpongeSuitCapacity.Inventory_SpongeSuitCapacity_C
/Supraworld/Abilities/Stationary/Inventory_Stationary.Inventory_Stationary_C
/Supraworld/Abilities/Strength/Inventory_Strength.Inventory_Strength_C
/Supraworld/Abilities/ThoughtReading/Inventory_ThoughtReading.Inventory_ThoughtReading_C
/Supraworld/Abilities/Toothpick/Lyra/Inventory_Toothpick.Inventory_Toothpick_C
/Supraworld/Abilities/Toothpick/Upgrades/Cooldown/Inventory_ToothpickCooldown.Inventory_ToothpickCooldown_C
/Supraworld/Abilities/Toothpick/Upgrades/CritChance/Inventory_ToothpickCritChance.Inventory_ToothpickCritChance_C
/Supraworld/Abilities/Toothpick/Upgrades/Damage/Inventory_ToothpickDamage.Inventory_ToothpickDamage_C
```

</details>

<details>
<summary>Full list of equipment (click to expand)</summary>

You can find it in game console with `find equipment_ _c`.

```
/Supraworld/Abilities/AbilityScreen/Equipment_AbilityScreen.Equipment_AbilityScreen_C
/Supraworld/Abilities/BlowGun/Core/Equipment_BlowGun.Equipment_BlowGun_C
/Supraworld/Abilities/Camera/Equipment_Camera.Equipment_Camera_C
/Supraworld/Abilities/Crouch/Equipment_Crouch.Equipment_Crouch_C
/Supraworld/Abilities/Dash/Equipment_Dash.Equipment_Dash_C
/Supraworld/Abilities/Dash/Upgrades/Burst/Equipment_DashBurstDamage.Equipment_DashBurstDamage_C
/Supraworld/Abilities/Dash/Upgrades/Burst/Equipment_DashBurstRangeMultiplier.Equipment_DashBurstRangeMultiplier_C
/Supraworld/Abilities/Dash/Upgrades/Cooldown/Equipment_DashCooldown.Equipment_DashCooldown_C
/Supraworld/Abilities/Dash/Upgrades/CritChance/Equipment_DashCritChance.Equipment_DashCritChance_C
/Supraworld/Abilities/Dash/Upgrades/Damage/Equipment_DashDamage.Equipment_DashDamage_C
/Supraworld/Abilities/Ghost/Equipment_ThirdEye.Equipment_ThirdEye_C
/Supraworld/Abilities/Jump/JumpHeight/Equipment_JumpHeightDouble.Equipment_JumpHeightDouble_C
/Supraworld/Abilities/Jump/Jumps/Equipment_JumpsAddOne.Equipment_JumpsAddOne_C
/Supraworld/Abilities/LaserWalk/Equipment_LaserWalk.Equipment_LaserWalk_C
/Supraworld/Abilities/MindControl/Equipment_MindControl.Equipment_MindControl_C
/Supraworld/Abilities/MindVision/Equipment_MindVision.Equipment_MindVision_C
/Supraworld/Abilities/PlayerMap/Equipment_Map.Equipment_Map_C
/Supraworld/Abilities/Run/Equipment_Run.Equipment_Run_C
/Supraworld/Abilities/Shield/Equipment_Shield.Equipment_Shield_C
/Supraworld/Abilities/Shield/Equipment_ShieldDown.Equipment_ShieldDown_C
/Supraworld/Abilities/Shield/Equipment_ShieldUp.Equipment_ShieldUp_C
/Supraworld/Abilities/SmellImmunity/Equipment_SmellImmunity.Equipment_SmellImmunity_C
/Supraworld/Abilities/SolversGuide/Equipment_SolversGuide.Equipment_SolversGuide_C
/Supraworld/Abilities/Spark/Equipment_Spark.Equipment_Spark_C
/Supraworld/Abilities/SpongeSuit/Upgrades/Equipment_SpongeSuit.Equipment_SpongeSuit_C
/Supraworld/Abilities/SpongeSuit/Upgrades/Equipment_SpongeSuitCapacityAddOne.Equipment_SpongeSuitCapacityAddOne_C
/Supraworld/Abilities/Stationary/Equipment_Stationary.Equipment_Stationary_C
/Supraworld/Abilities/Strength/Equipment_Strength.Equipment_Strength_C
/Supraworld/Abilities/ThoughtReading/Equipment_ThoughtReading.Equipment_ThoughtReading_C
/Supraworld/Abilities/Toothpick/Lyra/Equipment_Toothpick.Equipment_Toothpick_C
/Supraworld/Abilities/Toothpick/Upgrades/Cooldown/Equipment_ToothpickCooldown.Equipment_ToothpickCooldown_C
/Supraworld/Abilities/Toothpick/Upgrades/CritChance/Equipment_ToothpickCritChance.Equipment_ToothpickCritChance_C
```

</details>

## BP Mods

I also worked on BP mods, but Lua is just cleaner. You also would have to package for exact engine version.

See https://youtu.be/fB3yT85XhVA

* To mark chunks, tick `Generate Chunks` in project settings and `Allow ChunkID Assignments` in Editor settings.
* To package unreference chunks, tick "Cook everything in the project content directory (ignore list of maps below)".
* If material doesn't work (e.g. retainer box mask) untick "share material shader code" in project settings.

See https://github.com/joric/SupraMods for details.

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
* https://forums.nexusmods.com/topic/13480550-changes-to-how-we-review-community-game-extensions/
* https://github.com/Dmgvol/UE_Modding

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
[GameSettings.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/GameSettings.lua
[Minimap.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/Minimap.lua
[PlayerProperties.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/PlayerProperties.lua
[Inventory.lua]: https://github.com/joric/SupraTools/blob/main/Scripts/Inventory.lua

[GrantAbilities.lua]: https://github.com/joric/SupraTools/blob/88c0b1f7e577433b97e29a6f917bdf3cdd95acd7/Scripts/GrantAbilities.lua
[DeployItems.lua]: https://github.com/joric/SupraTools/blob/88c0b1f7e577433b97e29a6f917bdf3cdd95acd7/Scripts/DeployItems.lua
