---
ns: MISC
confidence: verified-medium
---
## _REQUEST_OUTFIT_COLLECTION

```c
// 0xF3C87E2F9F2FF6B1
int _REQUEST_OUTFIT_COLLECTION();
```

Takes a free outfit collection from the game's pool and returns its handle. The collection starts empty and must be given back with _RELEASE_OUTFIT_COLLECTION.

### Handle

The handle is an integer made of a generation in the high 16 bits and the slot index in the low 16 bits (`0x780042` is slot `0x42`, generation `0x78`). A slot that is released and requested again comes back with the next generation (`0x790042`), so two collections taken one after the other have different handles. The game's scripts keep -1 in the variable that holds the handle while they have none: they store the result, use it, release it and put -1 back.

### Using it

A new collection holds no item: `_GET_ELEMENTS_OF_OUTFIT` returns false for it. Fill it with `_INSERT_OUTFIT_COLLECTION_ITEM` (an item is the kit hash in the low 32 bits and its state in the high 32 bits) or with the `_COPY_*_TO_OUTFIT_COLLECTION` natives, read it with `_GET_ELEMENTS_OF_OUTFIT` and change it with the other `_REMOVE_OUTFIT_COLLECTION_*` natives. The pool is small and shared with the game's own scripts: every handle taken must be released.

### Usage in game scripts

Scripts request a collection, copy a ped's outfit or appearance into it, add or remove kits, store it on a persistent character with `_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT` or apply it to a ped, then release it.

### Applying a collection

A collection does not change a ped by itself: handing it to `_FORCE_APPLY_OUTFIT_FROM_COLLECTION_TO_PED` answers true without making the ped wear anything when called from a vi-scripting script.

## Return value
The handle of the new, empty outfit collection (generation in the high 16 bits, slot index in the low 16 bits).

## Examples
Build a temporary outfit and count its items

```lua
local collection = RequestOutfitCollection()
InsertOutfitCollectionItem(collection, 0xDAF6AC13 | (0xCA9532A << 32))
local elements = NativeBuffer(32)
GetElementsOfOutfit(collection, elements, 1)
local count = Memory.ReadScriptArray(elements:ReadInt64(0))
print(('Collection 0x%X holds %d item'):format(collection, count))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E8F4A0",
 "calls": 150,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "() -> handle: FUN_141ad8d40(out, &, 6) takes a free 0x80-byte slot of the collection pool (DAT_1478a34d4) with type 6 and returns (generation << 16) | index; scripts then fill it (0x01905CE10F8F2159(ped, h), 0x702229C7017811F7(h, item)) and store it on a perschar (0xFE3B247C095DE5E5); between REPORT_POLICE_SPOTTED_PLAYER and RESET_PLAYER_ARREST_STATE"
}
```
