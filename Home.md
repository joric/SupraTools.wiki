Welcome to the SupraTools wiki! Also see [Supraworld Interactve Map](https://github.com/joric/supraworld/wiki/) wiki.

* Source code: https://github.com/joric/SupraTools/

## Installation

* Download latest experimental UE4SS-RE from [UE4SS-RE releases](https://github.com/UE4SS-RE/RE-UE4SS/releases) (latest tested build is [UE4SS_v3.0.1-526-g0967ff5.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/UE4SS_v3.0.1-526-g0967ff5.zip)).
* Copy `ue4ss` folder and `dwmapi.dll` to `Binaries/Win64` (next to Win64 shipping exe).
* Copy files from the [repository](https://github.com/joric/SupraTools) or [releases](https://github.com/joric/SupraTools/releases) to `ue4ss/Mods/SupraTools` (e.g. `ue4ss/Mods/SupraTools/Scripts/main.lua`).
* Optionally, edit engine version in `ue4ss/UE4SS-settings.ini` for UE 5.6.1+ games (Supraworld 7708+), e.g:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 6
```

* Run the game.
* Check `ue4ss/UE4SS.log` for issues.

Experimental UE4SS-RE works for UE4 games as well. Actually, all the scripts work with all Supra games: [Supraworld](https://store.steampowered.com/app/1869290/Supraworld/), [Supraland](https://store.steampowered.com/app/813630/Supraland/), [Supraland Crash](https://store.steampowered.com/app/1093730/Supraland_Crash/) and [Supraland: Six Inches Under](https://store.steampowered.com/app/1522870/Supraland_Six_Inches_Under/) (just leave the engine version blank for autodetect).

## Scripts

UE4SS enables in-game console (~), but the standard console cheats, such as `fly` and `ghost` usually don't work and `toggledebugcamera` doesn't untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)), so you need [Scripts](https://github.com/joric/SupraTools/tree/main/Scripts) (they are included in this mod).

Script | Key | Version | Comment
:--|:--:|:--:|:--
Fast Travel | F | 1.0.0 | Fast Travel (teleport to mouse location, you must have the game map opened)
Suit Refill | R | 1.0.0 | Sponge Suit Refill (first fill must be manual)
Debug Camera | MMB | 1.0.0 | toggles Debug Camera mode, LMB to teleport player to mouse target
Spawn Things | Ctrl+RMB | 1.0.0 | Spawns things at cursor (currently sponge suit)
Remote Control | RMB | 1.0.0 | Remote Control (unlocks closed doors, opens boxes, etc.)
Grab Object | G | 1.0.1 | Grabs objects (eggs, hats, magnets) from distance. Sometimes grabs statics.
Game Stats | Ctlr+Z | 1.0.1 | Tries to add in-game UI, fails miserably (hangs on SetText).
Autocollect | Ctrl+X | 1.0.1 | Picks up all coins and tries to collects all secrets on the map automatically.
Skip Cutscenes | Ctrl+C | 1.0.1 | Removes cutscene trigger volumes (may break the game) and stops cinematics.
Grant Ability | Ctrl+G | 1.0.1 | Grants all abilities (no Force cube, because it's legacy ability)

Some scripts may be unpublished, use repository for the latest version. Some scripts run on load without shortcuts (Unblock EA).

There are few abilities that have shop item interface and can be summoned in the console, e.g `summon ShopItem_PlayerMap_C`, `summon ShopItem_SpongeSuit_C` and `summon ShopItem_SolverGuidePage_C`. Other abilities don't have shopitem instances.

* The Spark ability ("Use pointy metal ends to zap through them."), tagged in one secret area and in the room with corks (someone zaps through the wall after the dialogue) doesn't seem implemented in 7925, there is no IA (input actions) for it.
* MindVision ability can be obtained from the egg in the vacuum machine (using cheat engine flying mode), but it doesn't do much, it just of puts the player in a selected pawn that doesn't move (hold E to apply).
* MindPosession (upgrade to MindVision that adds controls) is unfinished and permanently breaks your controls, so I commented it out. There's a hidden egg with MindPosession but it just appears empty if you call SetExists on it.
* Force Cube is legacy ability, so it cannot be granted with Lyra. You can get the force cube in the very beginning, if you teleport outside of the cutscene triggering volume. You can also summon it with `summon ForceCube_C`.

<details>
<summary>Shield ability (click to expand)</summary>

![shield](https://github.com/user-attachments/assets/3b880085-c9d8-4086-a5bb-6c5d8bf84c8f)

</details>

<details>
<summary>Abilities list (click to expand)</summary>

![abilities](https://github.com/user-attachments/assets/3fa23e33-56d7-4b79-a18c-a23d5f4267e9)

</details>

### Fast Travel

Open ingame map, point cursor to location, press "F". It is very experimental, but works as a charm.

<details>
<summary>Video (click to expand)</summary>

https://github.com/user-attachments/assets/048e6266-74bb-40d1-a8b3-d3fbe9c04d60

</details>

If you didn't pick the map ability yet, use `summon ShopItem_PlayerMap_C` in the game console (~).

### Debug Camera

Experimental fly/teleport script (uses debug camera). 

* Middle click to toggle fly mode
* Left click to teleport to cursor
* Rotate mouse wheel to alter flying speed (Use it!)

The script also fixes [#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514) so you can use `toggledebugcamera` and `teleport` from console (~) though the built-in teleport command only works for the line of sight.

Still occasionally crashes on teleport, despite time throttling and thread context. If you know how to fix the crashes, post the solution to issues. If it constantly hangs on teleport, try replacing the UE4SS folder with a fresh one, it helps.

### Spawn Things

Uses `StaticFindObject` and deferred spawning. It also has to be guarded with timeout and run in a game thread. 

<details>
<summary>Picture (click to expand)</summary>

![supraworld_spawning](https://github.com/user-attachments/assets/7c1f15ff-3b41-49fb-aa31-4d62e2fcbdf4)

</details>

I will probably add UI later. You can also spawn items using `summon` console command (~), e.g. `summon Bush_C`.

### Suit Refill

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

### Unblock EA

Unblocks Early Access walls (sets wall collision to false) automatically on load.

### Remote Control

Unlocks closed doors, opens boxes, flips switches, presses buttons from far away on right mouse click. Very handy!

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
* https://www.nexusmods.com/supraworld/mods/1 SupraTools on NexusMods