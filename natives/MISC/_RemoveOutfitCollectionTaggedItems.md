---
ns: MISC
aliases: ["_REMOVE_PERSCHAR_OUTFIT"]
confidence: verified-medium
---
## _REMOVE_OUTFIT_COLLECTION_TAGGED_ITEMS

```c
// 0xE5F19E66941F1B31
void _REMOVE_OUTFIT_COLLECTION_TAGGED_ITEMS(int outfitCollection, BOOL addDefaultFaceKits);
```

Removes from an outfit collection every item whose kit belongs to one of six fixed appearance categories; when the second argument is true it then inserts Lucia's four default face kits (brows and lashes) in their base state.

### Removal

The collection is walked once per category hash and every item whose kit category equals it is taken out. The six categories are `0xD45CC3CE`, `0xA9B16C2E`, `0x0242A48F`, `0x637BC818`, `0xDFB2BD42` and `0xB451C220`: the same six the game's scripts look for when they collect a ped's removable appearance extras. None of the 40 kits Lucia wears belongs to one of them, so a collection copied from her loses nothing, and a shorts kit (`0xDAF6AC13`) stays after the call. Items of other categories are never touched.

### The second argument

With `false` nothing else happens. With `true` the native adds four kits in the `base` state to the collection (an item already there is kept once): `0x2E50B2E8` (brows), `0x776B20B8`, `0x5305781B` (lashes) and `0x72C83830`, which are the face kits of Lucia. On an empty collection the call with `true` leaves exactly these four items, whatever the ped.

### Usage in game scripts

Scripts call it with `true` on a collection filled from the player when the female player wears an item of category `0x00636E10`, then apply the collection back. They get the face kits back after the extras were removed.

### Reading the result

Read the collection with `_GET_ELEMENTS_OF_OUTFIT(collection, buffer, 1)`. Each element is 8 bytes: the kit in the low 4 bytes and its state in the high 4 bytes.

## Parameters
* **outfitCollection**: Handle of an outfit collection obtained from _REQUEST_OUTFIT_COLLECTION.
* **addDefaultFaceKits**: When true, also inserts the four default face kits (brows and lashes) in the base state after the removal.

## Examples
List the kits left in a collection after clearing the tagged items

```lua
local collection = RequestOutfitCollection()
RemoveOutfitCollectionTaggedItems(collection, true)
local elements = NativeBuffer(32)
GetElementsOfOutfit(collection, elements, 1)
local count, first, size = Memory.ReadScriptArray(elements:ReadInt64(0))
local kits = {}
for i = 0, (count or 0) - 1 do
    kits[#kits + 1] = Memory.ReadUInt(first + i * size)
    print(('kit 0x%08X'):format(kits[#kits]))
end
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E8F230",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "estimate": "MISC::_REMOVE_OUTFIT_COLLECTION_TAGGED_ITEMS",
 "estimate_confidence": "low",
 "estimate_evidence": "for each of a fixed 3-hash category list (141d8e300) removes collection items of that kit type under the outfit lock (141ad8ab0); with toggle also applies a second pass; scripts call it on a collection when ped has 0x00636E10"
}
```
