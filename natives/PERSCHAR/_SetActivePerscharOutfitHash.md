---
ns: PERSCHAR
confidence: verified-high
---
## _SET_ACTIVE_PERSCHAR_OUTFIT_HASH

```c
// 0xD6F4C201E1AFE58E
void _SET_ACTIVE_PERSCHAR_OUTFIT_HASH(int perscharHash, Hash outfitHash, BOOL isStoredSlot);
```

Sets the outfit hash of a persistent character in one of its two outfit slots, chosen by the last argument, and refreshes the character's spawned ped.

### Slots

Each persistent character stores two outfit hashes. `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH(perschar, false)` and `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH(perschar, true)` read them back; this native writes the slot picked by `isStoredSlot`. Writing one slot leaves the other untouched. Game scripts usually write both, first with `true` then with `false`, when they put a character into an outfit.

### Notes

- Writing the hash a slot already holds does nothing.
- Both slots of Lucia and Jason hold `0x9D26590D`, their default outfit, in a normal game.
- The hash is only stored: setting a known outfit hash does not by itself add or remove clothing kits. Scripts copy an outfit collection to the character first (`_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT`) and then set the hash.
- Restore the original hashes when a script is done with the character.

## Parameters
* **perscharHash**: Hash of the persistent character, such as joaat('player_lucia') or joaat('player_jason'); for the current player, `_GET_PLAYER_CHARACTER_HASH(GET_PLAYER_INDEX())`.
* **outfitHash**: Outfit hash to store, for example `0x9D26590D` (default outfit) or `0xEBB951C3`.
* **isStoredSlot**: Selects the slot written: true for the one read by `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH(perschar, true)`, false for the one read with false.

## Examples
Change a character's active outfit hash and put it back

```lua
local originalOutfit = GetActivePerscharOutfitHash(perschar, false)
SetActivePerscharOutfitHash(perschar, 0xEBB951C3, false)
local activeOutfit = GetActivePerscharOutfitHash(perschar, false)
print(('Active outfit: %X'):format(activeOutfit & 0xFFFFFFFF))
SetActivePerscharOutfitHash(perschar, originalOutfit, false)
```

## Research
```json
{
 "rva": "0x03E8FDA0",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(perschar hash, outfit hash, bool): FUN_142771980 binary-searches the perschar table DAT_1478aba10 (0x948) and stores the hash at +0x24 when bool else +0x20 (FUN_142771c40 first unless 0x3DB5F65A), then refreshes the spawned ped; exactly the two fields _GET_ACTIVE_PERSCHAR_OUTFIT_HASH (0x191B, perschar, bool) reads; literals player_jason/player_lucia; between RETAIN_ENTITY_IN_INTERIOR and SET_ALL_"
}
```
