---
ns: MISC
confidence: verified-high
---
## _RELEASE_OUTFIT_COLLECTION

```c
// 0x8D7FC24751107432
void _RELEASE_OUTFIT_COLLECTION(int outfitCollection);
```

Gives an outfit collection back to the game and frees its slot. The handle stops resolving: natives that read the collection answer false for it.

### Handles

A collection handle returned by `_REQUEST_OUTFIT_COLLECTION` packs a slot index in its low 16 bits and a generation in its high 16 bits (for example `0x9B0042`). Releasing the handle frees the slot. The next request reused the same slot index with the generation raised by one (`0x9B0042` then `0x9C0042`), so the old handle never points at the new collection: `_GET_ELEMENTS_OF_OUTFIT` on it keeps returning false.

### Safe to repeat

Releasing a handle that is already released, or -1, does nothing. A script can therefore store -1 after releasing and release again without a check, which is what the game's scripts do.

### Collections kept by a persistent character

A collection that a persistent character holds (stored with `_SET_HANDLE_OF_PERSCHAR_OUTFIT`) is not freed by this native: the game checks the persistent characters first and leaves the slot alone when one of them owns the handle. This comes from the game's code; it was not tried on the player's own collections.

### Usage in game scripts

Scripts that call `_REQUEST_OUTFIT_COLLECTION` release the handle when they are done, often right after a `_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT` or an `_ADD_INVENTORY_ITEM_TO_PED`, and set their variable to -1 so a later cleanup cannot release it twice.

## Parameters
* **outfitCollection**: The collection handle from `_REQUEST_OUTFIT_COLLECTION`. -1 and already released handles are ignored.

## Examples
Release a collection and check that its handle is dead

```lua
local collection = RequestOutfitCollection()
InsertOutfitCollectionItem(collection, 0xDC09F658 | (joaat('base') << 32))
local out = NativeBuffer(32)
local before = GetElementsOfOutfit(collection, out, 0)
ReleaseOutfitCollection(collection)
local after = GetElementsOfOutfit(collection, out, 0)
print(('readable before release: %s, after: %s'):format(tostring(before), tostring(after)))
```

## Research
```json
{
 "rva": "0x03E8EE50",
 "calls": 273,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(handle): FUN_143e9a140 frees the slot (FUN_141ad8a70) of the outfit collection pool unless FUN_142776b30 still holds it (perschar-owned); scripts release the handles 0xF3C8 created and set them to -1; between PIN_INTERIOR_IN_MEMORY and REMOVE_DISPATCH_SPAWN_BLOCKING_AREA"
}
```
