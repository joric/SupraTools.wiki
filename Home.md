Welcome to the SupraTools wiki! Also see [Supraworld](https://github.com/joric/supraworld/wiki/) map wiki.

* Source code: https://github.com/joric/SupraTools/

## Installation

* Download latest UE4SS-RE: https://github.com/UE4SS-RE/RE-UE4SS/releases
* Copy `ue4ss` folder and `dwmapi.dll` to `Binaries/Win64`, next to `*Win64-Shipping exe`.
* Copy all the files in the repository/archive to `ue4ss/Mods/SupraTools` folder.
* UE 5.6.1+ releases (Supraworld) may need editing `ue4ss/UE4SS-settings.ini`, e.g.:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 6
```

* Run the game.
* Check `ue4ss/UE4SS.log` for issues.

## Scripts

After installation, the main script should be in the `Binaries/Win64/ue4ss/Mods/SupraTools/main.lua`, launch the game it starts automatically.

UE4SS enables console, but standard cheats don't work and `toggledebugcamera` doesn't untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)), so you need scripts.

Hotkeys are subject to change and I usually reserve <kbd>Q</kbd> and <kbd>Z</kbd> for quicksave/quickload so, the current hotkeys are:

* <kbd>F</kbd> - Fast Travel (teleport to mouse location, you must have the game map opened in the game inventory).
* <kbd>MMB</kbd> - toggles Debug Camera mode, <kbd>LMB</kbd> to teleport player to mouse target.
* <kbd>Ctrl</kbd> + <kbd>RMB</kbd> - Spawn Things (experimental, edit script file to change thing).
* <kbd>RMB</kbd> - Remote Control (unlocks closed doors, opens boxes, etc.).
* <kbd>R</kbd> - Suit Refill (first fill must be manual, it remembers the last fill).

The scripts actually work with other Supra games, namely "Supraland", "Supraland Crash" and "Suprland: Six Inches Under".

### Fast Travel

Open ingame map, point cursor to location, press "T". It is very experimental, but works as a charm.

https://github.com/user-attachments/assets/048e6266-74bb-40d1-a8b3-d3fbe9c04d60

### Debug Camera

Experimental teleport script (uses debug camera). Middle click to fly, left click to teleport, mouse wheel to alter flying speed. Still occasionally crashes on teleport, despite time throttling and thread context. If you know how to fix the crashes, post the solution to issues.

This script also fixes [#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514) so you can use `toggledebugcamera` and `teleport` from console though the built-in teleport command only works for the line of sight.

If it hangs on teleport, try replacing the whole UE4SS folder with a fresh one, it helps.

### Spawn Things

Use `StaticFindObject` and deferred spawning:

```lua
local statics = UEHelpers.GetGameplayStatics
local actorClass = StaticFindObject('/Supraworld/Levelobjects/Carriables/ButtonBattery.ButtonBattery_C')
local transform = UEHelpers.GetKismetMathLibrary:MakeTransform(Location, Rotation, Scale)
local deferredActor = statics.BeginDeferredActorSpawnFromClass(world, actorClass, transform, 0, nil, 0)
statics.FinishSpawningActor(deferredActor, transform, 0)
```

It also has to be guarded with timeout and run in a game thread. 

![supraworld_spawning](https://github.com/user-attachments/assets/7c1f15ff-3b41-49fb-aa31-4d62e2fcbdf4)

I will probably add UI later. You can also spawn items using `summon` console command, e.g. `summon Bush_C`.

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

Using UE4SS scripting to refill `Equippable_SpongeSuit_C` is much more convenient, you just call an API function on a hotkey.

* You can dump lua API for all classes into the `Mods/shared/types` using `Dump Lua Bindings` (`Dumpers` tab).

### Unblock EA

Unblocks Early Access walls (sets collision to false) automatically on load.

### Remote Control

Unlocks closed doors, opens boxes, flips switches, presses buttons from far away on right mouse click.

### Autocollect

Picks up all coins and tries to collects all secrets on the map automatically (currently on <kbd>Ctrl</kbd>+<kbd>P</kbd>).

## Notes

* Do not use `FindFirstOf("Character")` to get the player, because it's also a newly-created enemy in the fight scenes.
* Debug camera `FindFirstOf("DebugCameraController")` needs valid (reapplied) `CheatManager` property to untoggle.
* Teleport cheat `DebugCameraController.CheatManager:Teleport()` works, but uses collisions and needs line of sight.
* The `K2_TeleportTo` function is unsafe, has to be guarded with `ExecuteInGameThread` and `ExecuteWithDelay`.
* Use "F3" key to see the class name of the object you're looking at in the UE4SS console (default `LineTraceMod`).

You can call functions from Debugging tools. E.g. you can open the door by looking for its name in Live View (use F3 in LineTraceMod to get the name), opening "Find Functions" and calling "Open".

## Console Commands

UE4SS adds some console commands to the game console enabled by <kbd>~</kbd> or <kbd>F10</kbd> (standard `ConsoleCommandsMod`).

* You can dump object properties in game console as `dump_object PlayerMapActor_C`.
* Use `summon` to spawn assets at player location, e.g. `summon Bush_C`.
* Use `set` to set object properties.

## References

* https://github.com/w1zlm/supraworld-mods
* https://joric.github.io/supraword/
* https://github.com/joric/supraworld/wiki/Modding

## Documentation

* https://www.unknowncheats.me/forum/cheat-engine-tables/713909-supraworld.html Supraworld Cheat Engine table
* https://fearlessrevolution.com/viewtopic.php?f=4&t=36405 Supraworld Cheat Engine table (flight mode)
* https://opm.fransbouma.com/uuuv5.htm Universal Unreal Engine 5 Unlocker (has free camera but teleport doesn't work)
* https://github.com/UE4SS-RE/RE-UE4SS/pull/972 Added UE4SS support for UE 5.6 (2025-08-22)
* https://github.com/UE4SS-RE/RE-UE4SS/issues/514 toggledebugcamera not "untoggling"
* https://discord.gg/TBu8mh2UHA ([Making a BP mod discussion](https://discord.com/channels/1148976194050605066/1148978383867351050/1408684105704542270)) UE4SS Discord
* https://github.com/Lpsd/FastTravelAnywhere FastTravelAnywhere Mod for Stalker 2
* https://pwmodding.wiki/docs/category/lua-modding Palworld modding wiki
* https://modding.wiki/en/hogwartslegacy/developers/luaexamples Hogwarts Legacy modding examples
