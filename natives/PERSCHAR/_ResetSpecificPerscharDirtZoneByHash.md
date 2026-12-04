---
ns: PERSCHAR
aliases: ["_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE"]
confidence: rage.tools exe-ghidra-medium
---
## _RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH

```c
// 0x1BEBB141206D576B
void _RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH(Hash perscharHash, Hash zoneHash);
```

Resets one dirt zone of a persistent character: removes that zone's dirt decals from its ped and restarts the zone's stored dirt state.

### Behaviour
The game finds the persistent character by its info hash, then the entry for the given zone in the character's stored zone list. If both exist, it removes the zone's dirt decals from the character's ped (when the ped exists), clears the zone's collection items, sets the entry's level back to unset (-1) and restarts its timers. An unknown character, or a zone the character has no entry for, does nothing.

Zone hashes are the `joaat` of the zone names used by the dirt tables: `headzone` (0xA40C2AD1), `upperzone` (0x6B1510E2), `lowerzone` (0x186C51D3) and `handzone` (0xBA9DBD81).

### Related natives
`_RESET_PERSCHAR_DIRT` runs the same routine for the default list of zones and `_RESET_SPECIFIC_PERSCHAR_DIRT_ZONES` for a script array of zones. `_SET_PERSCHAR_DIRT_ZONE_LEVEL` sets a zone's level.

### How the game uses it
A goal-context callback resets `handzone` with this native for one context, and `headzone` plus `handzone` (through the array form) for another, as when the character cleans their hands or face.

### Observed effect
On Lucia, setting `headzone`, `upperzone` and `lowerzone` to 1.0 and then to 100 changed nothing visible and `_GET_PED_DIRT_LEVEL` stayed at 1.048. Setting each zone to 0 and calling this native on each lowered `_GET_PED_DIRT_LEVEL` to 0.034.

## Parameters
* **perscharHash**: Info hash of the persistent character, as returned by `_GET_PERSCHAR_INFO_HASH` (for example `joaat('player_lucia')`).
* **zoneHash**: Hash of the dirt zone to reset, such as `joaat('headzone')`, `joaat('upperzone')`, `joaat('lowerzone')` or `joaat('handzone')`.

## Examples
Wash the player's hands

```lua
local perschar = GetPerscharIndexFromPedIndex(PlayerPedId())
if (IsPersistentCharacterValid(perschar)) then
    ResetSpecificPerscharDirtZoneByHash(GetPerscharInfoHash(perschar), joaat('handzone'))
end
```

## Research
```json
{
 "rva": "0x03E8FA30",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Finds the perschar record and one zone of the peddirt table, removes its decals and resets the zone timer; the list form 0x4A36 follows it in the layout, and a bare ..._ZONE would sort after ..._ZONES, so the single form takes a suffix."
}
```
