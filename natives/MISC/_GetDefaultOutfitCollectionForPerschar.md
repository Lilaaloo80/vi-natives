---
ns: MISC
aliases: ["_GET_DIRT_LEVEL_DATA"]
confidence: verified-medium
---
## _GET_DEFAULT_OUTFIT_COLLECTION_FOR_PERSCHAR

```c
// 0x9FB536C1F4096ED3
int _GET_DEFAULT_OUTFIT_COLLECTION_FOR_PERSCHAR(Hash perschar, Hash outfit, Any* outEntryHash);
```

Creates a new outfit collection holding the default (factory) outfit of a persistent character for the given outfit hash, and returns its handle. The collection must be released with _RELEASE_OUTFIT_COLLECTION.

### Behaviour

The native looks the character and the outfit hash up in the game's persistent-character table and builds a fresh collection from the matching default entry. The handle can be read with `_GET_ELEMENTS_OF_OUTFIT` (pass flags 1: flags 0 gives nothing) and always has to be released with `_RELEASE_OUTFIT_COLLECTION`.

With the outfit hash `0x3DB5F65A` (the one scripts use for a character's base appearance), `player_lucia` gives a collection of 24 kits and `player_jason` one of 33, every item in the `base` state. This is the character's default appearance, which differs from the live persistent outfit `_GET_HANDLE_OF_PERSCHAR_OUTFIT(character, 0x3DB5F65A)` that holds 36 kits for Lucia: three default kits (`0x9D40F390`, `0xAFA8B4C2`, `0xC3705DC9`) are replaced there by other kits of the same categories, and the live outfit adds kits of its own. For instance the default body-shape kit of Lucia has the category `bodyshapeoverride` and is not the one she wears.

### Unknown outfit

When the character has no default for the outfit hash (for example `0x9D26590D`, the active-outfit hash, or an arbitrary hash), the returned handle is `65535` (the game's empty handle, index `-1`) and `_GET_ELEMENTS_OF_OUTFIT` reports no elements. Test for `handle & 0xFFFF == 0xFFFF`, not for `-1`.

### Output hash

The last parameter receives one 32-bit hash that does not depend on the character or the outfit: it is chosen from the entries of the current game mode, and is `0xE4DF46D5` when none matches. In a test it was `0x47B03A5C` for both characters and also for the unknown outfit. Scripts keep a variable for it and never read it back.

## Parameters
* **perschar**: Hash of the persistent character, for example `joaat('player_lucia')` or `joaat('player_jason')`.
* **outfit**: Hash of the outfit whose default is wanted. `0x3DB5F65A` gives a character's base appearance.
* **outEntryHash**: Pointer to a 4-byte buffer that receives a 32-bit hash chosen from the current game mode's entries (0xE4DF46D5 when none matches).

## Return value
A handle to a new outfit collection with the default outfit, to release with _RELEASE_OUTFIT_COLLECTION; 65535 when the character has no default for that outfit.

## Examples
List the kits of a character's default outfit

```lua
local lucia = joaat('player_lucia')
local entryHash = NativeBuffer(16)
local collection = GetDefaultOutfitCollectionForPerschar(lucia, 0x3DB5F65A, entryHash)
local items = NativeBuffer(32)
local listed = 0
if (GetElementsOfOutfit(collection, items, 1)) then
    local count, first, size = Memory.ReadScriptArray(items:ReadInt64(0))
    for i = 0, count - 1 do
        local kit = Memory.ReadUInt(first + i * size)
        print(('%08X in category %08X'):format(kit, GetKitCategory(kit) & 0xFFFFFFFF))
        listed = listed + 1
    end
end
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E85170",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Searches the player-character table 14ab569c8 (as 2A61) by character, category 0x3DB5F65A and entry, builds an outfit collection (default handle 1498f7828); script passes the result to _GET_ELEMENTS_OF_OUTFIT and _RELEASE_OUTFIT_COLLECTION. | third blind reading agrees: _GET_DEFAULT_OUTFIT_COLLECTION"
}
```
