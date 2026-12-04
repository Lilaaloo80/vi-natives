---
ns: MISC
aliases: ["_IS_ITEM_IN_PERSCHAR_OUTFIT"]
confidence: verified-medium
---
## _INSERT_OUTFIT_COLLECTION_ITEM

```c
// 0x702229C7017811F7
BOOL _INSERT_OUTFIT_COLLECTION_ITEM(int collection, Any item);
```

Adds one item to an outfit collection: the item key packs a kit hash in its low 32 bits and a state hash in its high 32 bits. Returns true when the item was added.

### Item key
The item is one 64-bit value: `kit | (state << 32)`. The state is a hash the game knows; `joaat('base')` (0x44E21C90) is the plain state, and the clothes of Lucia and Jason also carry other states (for example the shoes of Lucia use 0x1E2F0834). A key with a state the game does not know (for example 1) is refused, and so is a key with a zero state or a zero key.

### Result
- `true`: the item was added.
- `false`: the handle is -1, the key is zero, the kit does not exist or the state is unknown, or the collection already holds that exact item. Adding the same item twice leaves one copy.

### Managed kits
Kits that `IsKitManaged` reports (body, head, hands, hair, body shape) are accepted, but `GetElementsOfOutfit(collection, buffer, 0)` leaves them out of its array; passing 1 as its last argument lists them too.

### Notes
The collection comes from `RequestOutfitCollection` and should be given back with `ReleaseOutfitCollection`. Scripts fill it from the included kits of a named outfit, skipping managed kits and outfits, then store it on a persistent character with `SetHandleOfPerscharOutfit`. Calling it on a handle that was already released still returned true in a test, so do not reuse released handles.

## Parameters
* **collection**: Handle of an outfit collection, from RequestOutfitCollection.
* **item**: The item key: a kit hash in the low 32 bits and a state hash in the high 32 bits.

## Return value
True when the item was added to the collection; false when it was refused or is already in it.

## Examples
Add two kits to a collection and read the items back

```lua
local collection = RequestOutfitCollection()
local base = joaat('base')
local shorts = 0xDAF6AC13 | (base << 32)
local head = 0x144E6EE3 | (base << 32)
print(InsertOutfitCollectionItem(collection, shorts), InsertOutfitCollectionItem(collection, head))
for flags = 0, 1 do
    local buffer = NativeBuffer(16)
    GetElementsOfOutfit(collection, buffer, flags)
    local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
    print(('flags %d: %d item(s)'):format(flags, count or 0))
    for index = 0, (count or 0) - 1 do
        print(('  0x%016X'):format(Memory.ReadInt64(first + index * size)))
    end
end
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E82810",
 "calls": 84,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(collection handle, item key) -> bool: rejects handle -1 or zero key, then 0x141d8e120(&key, handle, 0, 0), the outfit collection helper _COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT uses; scripts add a built item key to a perschar outfit collection | blind second reading: _INSERT_OUTFIT_COLLECTION_ITEM"
}
```
