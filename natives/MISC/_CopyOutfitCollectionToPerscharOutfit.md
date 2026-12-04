---
ns: MISC
confidence: verified-high
---
## _COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT

```c
// 0xFE3B247C095DE5E5
BOOL _COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT(int character, int outfitCollection, Hash outfit);
```

Replaces the items of an outfit stored on a persistent character with the items of an outfit collection, and returns true on success.

### Replacement

The stored outfit takes exactly the items of the collection: a stored outfit of 8 items given a collection of 3 holds those 3 afterwards. Nothing is merged. The collection itself is left untouched and still has to be given back with `_RELEASE_OUTFIT_COLLECTION`.

### Reading the stored outfit

`_GET_HANDLE_OF_PERSCHAR_OUTFIT(character, outfit)` returns the live handle of the stored outfit's collection; `_GET_ELEMENTS_OF_OUTFIT(handle, buffer, 1)` reads its items (8 bytes each, the kit hash in the low 4 bytes and its state in the high 4 bytes). Reading it again after the copy shows the new items.

### Restoring a stored outfit

Read the items first, then rebuild a collection with `_INSERT_OUTFIT_COLLECTION_ITEM` and copy it back: the stored outfit was restored item for item this way, states included.

### Failure

The result is false, and the stored outfit is unchanged, when the character hash or the outfit hash is unknown (the character has to already store an outfit under that hash: the native cannot create one) or when the collection handle is invalid.

### Outfit hashes seen in game scripts

- `0x9D26590D`: the active outfit of Lucia and Jason (`_GET_ACTIVE_PERSCHAR_OUTFIT_HASH`), three kits for Lucia.
- `0x3DB5F65A`: the stored appearance (body kits such as her body shape kit `0xE3213548`), filled with `_COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION`.
- `0xEBB951C3`, `0x2750D0B2`, `0xD7DCBFC1`: other outfits the scripts keep per character, for example for a mission or a prison outfit.

The typical sequence in scripts is: `_REQUEST_OUTFIT_COLLECTION`, fill it from a ped with `_COPY_PED_BASE_OUTFIT_TO_COLLECTION` or `_COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION`, call this native, `_RELEASE_OUTFIT_COLLECTION`.

## Parameters
* **character**: Hash of the persistent character that owns the outfit, such as joaat('player_lucia') or the value of _GET_PERSCHAR_INFO_HASH for the player's ped.
* **outfitCollection**: Handle of the outfit collection whose items are copied, obtained from _REQUEST_OUTFIT_COLLECTION.
* **outfit**: Hash under which the character stores the outfit to overwrite, such as 0x9D26590D for the active outfit. The character must already have an outfit under it.

## Return value
true when the stored outfit was replaced, false when the character, the outfit or the collection is not valid.

## Examples
Overwrite a stored outfit with the clothes the player wears

```lua
local ped = PlayerPedId()
local character = GetPerscharInfoHash(GetPerscharIndexFromPedIndex(ped))
local outfit = 0xEBB951C3
local collection = RequestOutfitCollection()
CopyPedBaseOutfitToCollection(ped, collection)
local stored = CopyOutfitCollectionToPerscharOutfit(character, collection, outfit)
local buffer = NativeBuffer(32)
GetElementsOfOutfit(GetHandleOfPerscharOutfit(character, outfit), buffer, 1)
local count = Memory.ReadScriptArray(buffer:ReadInt64(0))
print(('stored: %s, the outfit now holds %d items'):format(tostring(stored), count or 0))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E83650",
 "calls": 51,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "1427c4bb0(charHash, collection, outfitHash): finds the 0x948 perschar record (DAT_1478aba10) by char hash, its outfit list (+0x10, 16-byte entries) by outfitHash, then copies the items of the given collection (141143140) into that stored outfit; call sites: _REQUEST_OUTFIT_COLLECTION -> fill from ped -> this(0x072B3FF4 player_jason, coll, 0xEBB951C3) -> _RELEASE_OUTFIT_COLLECTION; 0x3DB5F65A speci"
}
```
