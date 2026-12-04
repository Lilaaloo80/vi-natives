---
ns: PERSCHAR
confidence: rage.tools exe-behaviour-medium
---
## _RESET_PERSCHAR_DIRT

```c
// 0xB97DFBC724BFCF47
void _RESET_PERSCHAR_DIRT(Hash perscharHash);
```

Cleans every dirt zone of a persistent character: removes the dirt decals from its ped and resets each zone's stored dirt state.

### Behaviour
The game looks the persistent character up by its info hash in the persistent-character table, then walks the default list of dirt zones. For each zone it removes the dirt decals from the character's ped (when the ped exists) and clears the zone's entries in the character's collection, then resets the zone's stored entry (level back to unset, timer restarted). It works on the stored state, so it also applies to a character whose ped is not spawned.

A hash of `0`, or a hash that is not in the table, makes the call return without doing anything.

### Related natives
`_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH` and `_RESET_SPECIFIC_PERSCHAR_DIRT_ZONES` run the same routine for one zone or a list of zones instead of the default list.

### How the game uses it
- A gameplay script sets the character's dirt intensity to `0`, then registers a one second timer whose callback calls this native for the player's character.
- Some scenes call it with the hash of `player_jason` or `player_lucia` when a chase or a prison sequence starts clean.
- A script that stores per-character dirt calls it when the stored value drops under `1.0` and the zone flag is `0`.

### Side effect to expect
Resetting dirt also lowers the value read by `_GET_PED_DIRT_LEVEL`: resetting the head, upper and lower zones one by one moved it from 1.048 to 0.034 on Lucia. The previous values are not restored by anything, so read them first if you need them back.

## Parameters
* **perscharHash**: Info hash of the persistent character, as returned by `_GET_PERSCHAR_INFO_HASH` (for example `joaat('player_lucia')` or `joaat('player_jason')`). 0 or an unknown hash does nothing.

## Examples
Clean the player's character

```lua
local perschar = GetPerscharIndexFromPedIndex(PlayerPedId())
if (IsPersistentCharacterValid(perschar)) then
    ResetPerscharDirt(GetPerscharInfoHash(perschar))
end
```

## Research
```json
{
 "rva": "0x03E8F8B0",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(perschar hash) -> void: 1427c96d0(hash, 0) finds the record in the persistent-character table DAT_1478aba10 (0x948 bytes), takes the default zone list (1427c2fb0) and, for each zone of the peddirt table DAT_14ab569f8 (built by 141bc7300 from \"peddirt.mountedModifier.%s\" / \"peddirt.rate.%s\"), removes the ped decals (145a585d0) and collection items (142777040) and resets the record's zone entry {-1"
}
```
