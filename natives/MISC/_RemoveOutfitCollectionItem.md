---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REMOVE_OUTFIT_COLLECTION_ITEM

```c
// 0x015459341C6A1F83
BOOL _REMOVE_OUTFIT_COLLECTION_ITEM(int outfitCollection, int kit);
```

Removes every item of a given kit from an outfit collection and returns true when the hash is a kit the game knows, false when it is not.

### Arguments

The first argument is a collection handle from `_REQUEST_OUTFIT_COLLECTION`. The second is a kit hash only (32 bits), not the 8-byte item that `_INSERT_OUTFIT_COLLECTION_ITEM` takes (kit in the low 4 bytes, state such as `base` in the high 4 bytes). The game deletes every entry of the collection's item list whose kit equals the hash, whatever its state.

### Result

In the game, on a fresh collection holding three kits (shoes `0xDC09F658`, tank top `0x18CD978D`, shorts `0xDAF6AC13`), removing the tank top returned true and `_GET_ELEMENTS_OF_OUTFIT` then listed only the shoes and the shorts. Removing the same kit again returned true and changed nothing: the result says the hash is a registered kit, not that something was deleted. A hash that is not a kit (`0x12345678`) returned false.

### Related natives

`_REMOVE_CONFLICTING_OUTFIT_COLLECTION_ITEMS` ends in the same removal, once for every kit of the body zones it is given.

### Caution

This page is classed as read from the game's code because a later sequence that released a collection, requested another one and called this native on it ended with the game process gone; whether this call was the cause was not established, and it could not be tried again. Use it on a collection you requested yourself, and release the collection when done.

### Usage in game scripts

Scripts remove the kit they have just taken off the player from the persistent character's outfit collection (fetched with the character hash and the active outfit hash), for instance a hat or a mask kit, and from a collection they requested for a job, passing the kit hash they read with `IS_META_PED_USING_COMPONENT` or a stored constant.

## Parameters
* **outfitCollection**: The collection handle from `_REQUEST_OUTFIT_COLLECTION`.
* **kit**: The kit hash to remove. Every item of that kit is deleted, whatever its state.

## Return value
True when the hash is a kit the game knows, even if the collection did not hold it; false for a hash that is not a kit.

## Examples
Take the tank top out of a collection

```lua
local tank, shoes = 0x18CD978D, 0xDC09F658
local collection = RequestOutfitCollection()
InsertOutfitCollectionItem(collection, tank | (joaat('base') << 32))
InsertOutfitCollectionItem(collection, shoes | (joaat('base') << 32))
local removed = RemoveOutfitCollectionItem(collection, tank)
local out = NativeBuffer(8)
GetElementsOfOutfit(collection, out, 0)
local count = Memory.ReadScriptArray(out:ReadInt64(0))
print(removed, count)
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E8F0B0",
 "calls": 92,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(outfitCollection int16, itemHash) -> bool: 142777040 under the outfit-collection lock 0x147895ab8, collection 142772490(index), item registered (140065fb0 / 143e479a0), then deletes every occurrence of the hash from list +0x50 (count +0x4c); same handle space as _REQUEST/_RELEASE_OUTFIT_COLLECTION"
}
```
