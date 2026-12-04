---
ns: PERSCHAR
confidence: verified-medium
---
## _RESET_STORED_PERSCHAR_OUTFIT

```c
// 0xA70D7ED4A603BE28
BOOL _RESET_STORED_PERSCHAR_OUTFIT(Hash perscharHash, Hash outfitSlotHash, Any* outValue);
```

Looks for an outfit collection stored for a persistent character under an outfit slot hash; if there is one, copies it back onto the character's outfit and releases it. Returns true when one was found.

### Behaviour

The native first writes a hash into the output cell, then looks up the collection stored for (character, outfit slot). When a collection exists it is copied back into the character's outfit (the same step as `_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT`) and released, and the native returns true. When nothing is stored it returns false.

### Notes

- Game scripts call it once per outfit slot hash, for example `0x1D58649E`, `0x687CB981`, `0x1116FCCB` and `0x89DB5AEC`, for the current player and the switch partner, and ignore the output cell.
- In a normal game these four slots answer true for both Lucia and Jason, while `0x9D26590D` (the default outfit hash), an unknown hash and a null character answer false.
- The output cell receives `0x47B03A5C` for both characters; scripts never read it.
- Calling it on slots with no pending change leaves the character's outfit hashes and appearance as they were.

## Parameters
* **perscharHash**: Hash of the persistent character, such as joaat('player_lucia'); for the current player, `_GET_PLAYER_CHARACTER_HASH(GET_PLAYER_INDEX())`.
* **outfitSlotHash**: Hash of the outfit slot to restore, such as `0x1D58649E` or `0x687CB981`.
* **outValue**: Pointer to a cell that receives a hash; scripts pass a scratch variable.

## Return value
True when a stored collection was found for the character and slot (and copied back), false otherwise.

## Examples
Restore one stored outfit slot of the player

```lua
local perschar = GetPlayerCharacterHash(GetPlayerIndex())
local out = NativeBuffer(8)
local restored = ResetStoredPerscharOutfit(perschar, 0x1D58649E, out)
print(restored and 'Stored outfit copied back' or 'Nothing stored for this slot')
```

## Research
```json
{
 "rva": "0x03E8FB10",
 "calls": 31,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "writes a default value to out, finds the collection stored for (perschar, outfit slot) (1427c30e0) and, if any, copies it back (1427c4bb0, shared with _COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT) and releases it; scripts loop over outfit slot hashes | blind second reading: _RESET_TO_PERSCHAR_OUTFIT"
}
```
