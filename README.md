# Arc's Name Replacer

**Version:** 2.0.2

**Compatible with:** STALKER Anomaly 1.5.3

## Description

Arc's Name Replacer randomly gives special names from `names.txt` to non-unique stalkers. Renamed stalkers show up on the map and can be followed in a dedicated PDA tracker tab.

**Save compatibility:** Can be installed or removed mid-save. Renamed stalkers keep their new names after the mod is removed. Names are saved so each one only appears once per save, and you can add new names to `names.txt` mid-save (see *Reset name pool* below).

## Requirements

- **[Mod App Creator (MAC)](https://www.moddb.com/mods/stalker-anomaly/addons/mod-app-creator-mac)**: required for the PDA tracker tab. The rest of the mod works without it.

## Installation

**Load order:** Arc's Name Replacer must load **after** MAC.

### MO2
1. Install MAC.
2. Install `Arc's Name Replacer.7z` with MO2.
3. Place `names.txt` in the root of your Anomaly directory (the same folder as `AnomalyLauncher.exe`).
4. Run the game.

### Manual
1. Install MAC.
2. Extract `Arc's Name Replacer.7z` and copy the `gamedata` folder into your Anomaly root directory.
3. Place `names.txt` in the root directory (the same folder as `AnomalyLauncher.exe`).
4. Run the game.

### names.txt format
One name per line. Encoding: UTF-8.

## MCM Settings

**Spawn chance vs. new game spawn chance:** *Spawn Chance* applies to stalkers as they spawn during play. *New Game Spawn Chance* is a one-time sweep at the start of a new game.

| Setting | Type | Default | Description |
|---|---|---|---|
| **Spawn Chance** | float 0-100 | 1 | Percentage chance for a stalker to be renamed. |
| **New Game Spawn Chance** | float 0-100 | 1 | On a new game, every stalker in the world (all maps) gets one roll at this chance to receive a special name. Separate from the regular spawn chance. Only applies at the start of a new game. |
| **Enable PDA Alerts** | bool | true | Turns PDA alerts on/off for when a stalker is renamed. |
| **Enable Death Alerts** | bool | true | Turns notifications on/off when you kill a renamed stalker. |
| **Generic Message Cooldown** | float 0-60 | 2 | Time in seconds between generic PDA alerts. Special named stalkers always notify regardless of this cooldown. |
| **Enable Map Markers** | bool | true | Shows a map marker for renamed stalkers until you meet or kill them. |
| **Faction Selection** | bool per faction | all true | Loners, Bandits, Duty, Freedom, Clear Sky, Ecologists, Mercenaries, Military, Monolith, Renegades, Sin, ISG and Zombied. If unticked, that faction will never receive a special name. |
| **Enable Debug Logging** | bool | false | Prints the remaining names in the pool and the current cooldown status to the log every 10 seconds. |
| **Reset Name Pool** | bool | false | Rebuilds the name pool from `names.txt`, excluding names already used by stalkers in this save. Use this after adding new names to `names.txt`. Acts like a button and resets to false on completion. |

## Custom Messages

You can add up to two custom messages per name:

1. **Appear message**: shown when the stalker appears. This does not apply to stalkers renamed by the new game sweep.
2. **Death message**: shown when the stalker dies.

Both use the same format.

Add entries to `special_messages` (appear) and `special_kill_messages` (death) in `gamedata/scripts/arc_name_replacer.script`, found in the MESSAGES AND SPECIAL NAMES section:

```lua
["Special Name"] = "%c[255,72,155,232]Arc: %c[default]\\nSpecial message",
```

How it works:
- `%c[255,72,155,232]` sets the sender's colour in ARGB format (alpha, red, green, blue).
- `Arc:` is the sender name. Change it to anything you like.
- `%c[default]` resets the text colour for the message body.
- `\\n` is a line break.
- **Don't forget the comma at the end of each entry.**

## Changelog

**v2.0.2:** Fixed issue with ID handling and IDs not being removed properly

**v2.0.1:** Fixed issue with factions and ranks not showing up for some stalkers

**v2.0.0:** Added new game sweep that rolls every stalker in the world, added faction filters, tracker UI overhaul, settings menu reorganised with section headers

**v1.9.5:** Added way to manually refresh names pool

**v1.9.4:** Changed name pool loading to allow for more names to be added mid save

**v1.9.3:** Deferred profile recovery to button in tracker and added search bar

**v1.9.2:** Added function to retrieve pre-1.9 update profiles for tracker

**v1.9.1:** Tracker now works on line of sight instead of on interaction

**v1.9:** Added tracker renamed stalkers, tracks last seen pos, status, name and faction

**v1.8.2:** Code cleaning and bug fixes

**v1.8.1:** Made hostiles no longer have markers

**v1.8:** Added toggleable map markers for renamed stalkers

**v1.7:** Added debugging tools

**v1.6:** Added cooldown for generic messages

**v1.5.1:** Added some more special messages

**v1.5:** Fixed issue where npc could be renamed when joining/leaving squad

**v1.4:** Added death alerts when the player kills a renamed npc

**v1.3:** Made the mod more efficient

**v1.2:** Added some more PDA alerts

**v1.1:** Added saving so that a name can only appear once in a save file

**v1:** Mod created
