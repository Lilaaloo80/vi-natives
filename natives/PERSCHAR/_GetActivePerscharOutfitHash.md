---
ns: PERSCHAR
confidence: verified-medium
---
## _GET_ACTIVE_PERSCHAR_OUTFIT_HASH

```c
// 0x191BF9A5317725A0
int _GET_ACTIVE_PERSCHAR_OUTFIT_HASH(Hash perscharHash, BOOL stored);
```

Returns the hash of the outfit a persistent character (Lucia, Jason) is wearing, or of the outfit kept in a second slot, selected by the boolean.

### Slots

The character record keeps two outfit hashes. `stored = false` reads the active outfit (the one the character wears now), `stored = true` reads the second slot. Game scripts compare the two, and a script that wants the character back in the second-slot outfit writes it with `SetActivePerscharOutfitHash(character, GetActivePerscharOutfitHash(character, true), false)`. In the game as found, both slots hold the same value for Lucia and for Jason.

### Values

The result is an outfit hash, returned as a signed 32-bit integer: mask it with `& 0xFFFFFFFF` before printing it as hex. Both characters report `0x9D26590D`, the outfit the scripts fall back to by default; `0xEBB951C3` and `0x44A72B72` are other values scripts compare against.

### Unknown characters

A hash that is not a persistent character (0, a name nobody owns) returns 0. The native only reads; it does not load or change any outfit.

## Parameters
* **perscharHash**: Hash of the persistent character, for example joaat('player_lucia') or joaat('player_jason'), or the value of GetPlayerCharacterHash.
* **stored**: false for the active outfit, true for the outfit in the second slot.

## Return value
The outfit hash for the chosen slot (signed 32-bit), or 0 when the character is unknown.

## Examples
Read Jason's active and second-slot outfit hashes

```lua
local currentOutfit = GetActivePerscharOutfitHash('player_jason', 0)
local storedOutfit = GetActivePerscharOutfitHash('player_jason', 1)
print(('current 0x%08X, stored 0x%08X, %s'):format(currentOutfit & 0xFFFFFFFF, storedOutfit & 0xFFFFFFFF, currentOutfit == storedOutfit and 'same outfit' or 'different'))
```

## Research
```json
{
 "rva": "0x03E848E0",
 "calls": 255,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(perschar hash, bool) -> uint: binary search of the perschar table DAT_1478aba10 (stride 0x948) returning field [8+bool] (+0x20 / +0x24); the value is the key 0x0E21 maps to an outfit collection (its items carry category joaat(\"hats\") 0x9925C067, FUN_141aaa820); scripts compare (p,0) with (p,1) and set the outfit to (p,1) when they differ, so 0 = current; between FORCE_ROOM_FOR_ENTITY and GET_ANGL"
}
```
