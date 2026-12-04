---
ns: PERSCHAR
confidence: verified-medium
---
## _SET_SAVED_PERSCHAR_OUTFIT_SOURCE

```c
// 0x5DEA1F1A979DE4FB
void _SET_SAVED_PERSCHAR_OUTFIT_SOURCE(Hash perscharHash, Hash outfit, int source);
```

Sets the source number stored on one of a playable character's saved outfits.

### Behaviour
The game finds the character by its info hash, then the entry of the given outfit in the character's outfit list, and writes the integer into the entry's source field. Each entry holds the outfit hash, its collection handle, a type and the source; this call only changes the source, `_SET_SAVED_PERSCHAR_OUTFIT_TYPE` changes the type, and `_SET_HANDLE_OF_PERSCHAR_OUTFIT` the handle. Nothing else is touched. An unknown character or an outfit that is not in the character's list does nothing. Any 32-bit value is stored as is (-1 reads back as 4294967295). The playable characters' entries all start with type 0 and source 0.

The value is read back with `_GET_SELECTED_CHARACTER_ITEM_VARIANT(perscharHash, outfit)`; the type is read with `_GET_SELECTED_CHARACTER_ITEM`.

### How the game uses it
When a script gives a character an outfit slot, it requests a collection, stores it with `_SET_HANDLE_OF_PERSCHAR_OUTFIT`, then sets the type and the source. A new outfit receives the lowest source number that no other outfit of the same type uses (a helper reads each outfit's type and source through the two getters above and picks the first free number); the other calls reset both fields to 0.

### Not tested
What the game does with the number (for example in a wardrobe menu or when saving) was not observed: the value was set, read back and put back to 0.

## Parameters
* **perscharHash**: Info hash of the playable character, as returned by `_GET_PERSCHAR_INFO_HASH` (for example `joaat('player_lucia')`).
* **outfit**: Hash of one of the character's outfits, such as the one returned by `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH`. An outfit that is not in the character's list is ignored.
* **source**: New source number of the outfit: 0 to reset it, or a number that no other outfit of the same type uses.

## Examples
Set the source number of the outfit the player wears

```lua
local perscharHash = GetPerscharInfoHash(GetPerscharIndexFromPedIndex(PlayerPedId()))
local outfit = GetActivePerscharOutfitHash(perscharHash, false)
SetSavedPerscharOutfitSource(perscharHash, outfit, 3)
```

## Research
```json
{
 "rva": "0x03E91590",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: binary-searches perschar table 0x1478aba10, then its outfit list (16-byte {hash,handle,+8,+0xc}) and writes +0xc. Scripts zero it after _SET_HANDLE_OF_PERSCHAR_OUTFIT, paired with 0xF33E (+8). Field meaning guessed."
}
```
