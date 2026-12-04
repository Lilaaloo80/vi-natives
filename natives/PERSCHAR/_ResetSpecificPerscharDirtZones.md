---
ns: PERSCHAR
confidence: rage.tools exe-behaviour-medium
---
## _RESET_SPECIFIC_PERSCHAR_DIRT_ZONES

```c
// 0x4A36708A59FA5270
void _RESET_SPECIFIC_PERSCHAR_DIRT_ZONES(Hash perscharHash, Any zoneHashes);
```

Resets a list of dirt zones of a persistent character in one call: for each listed zone, removes its dirt decals from the ped and restarts its stored dirt state.

### Behaviour
The list of zone hashes is read from a script array; zero entries are skipped. The game then runs, for each zone of the list, the same reset as `_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH`: it removes the zone's dirt decals from the character's ped (when the ped exists), clears the zone's collection items, sets the zone entry's level back to unset and restarts its timers. `_RESET_PERSCHAR_DIRT` is the same routine with the default list of every zone.

An unknown character does nothing. A zone the character has no entry for is skipped.

### The array argument
The second argument is a script array of 32-bit zone hashes, such as the `{ headzone, handzone }` array a script builds. A vi-scripting script cannot build a script array yet, so this form is not callable from Lua with a list; use `_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH` once per zone instead.

### How the game uses it
A goal-context callback calls it with `headzone` (0xA40C2AD1) and `handzone` (0xBA9DBD81) for one context, and calls the single-zone form with `handzone` alone for another, as when the character cleans their face and hands.

## Parameters
* **perscharHash**: Info hash of the persistent character, as returned by `_GET_PERSCHAR_INFO_HASH` (for example `joaat('player_lucia')`).
* **zoneHashes**: Script array of the zone hashes to reset (for example `headzone` and `handzone`). Entries equal to 0 are ignored.

## Research
```json
{
 "rva": "0x03E8FA80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(perschar hash, zone hash array) -> void: 143e97300 copies the non-zero hashes of the script array (count +8, stride +0x10, data +0x28) and calls 1427c96d0(perschar, list), the routine _RESET_PERSCHAR_DIRT runs with the default list; scripts pass {0xA40C2AD1 headzone, 0xBA9DBD81}; sorts directly after the single-zone 0x1BEB"
}
```
