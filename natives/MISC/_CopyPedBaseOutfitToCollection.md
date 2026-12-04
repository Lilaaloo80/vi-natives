---
ns: MISC
confidence: verified-high
---
## _COPY_PED_BASE_OUTFIT_TO_COLLECTION

```c
// 0x01905CE10F8F2159
BOOL _COPY_PED_BASE_OUTFIT_TO_COLLECTION(Ped ped, int outfitCollection);
```

Copies the clothes a ped is wearing (its base outfit, without the body appearance layers) into an outfit collection, replacing what the collection held, and returns true on success.

### What is copied

The collection receives the worn outfit only. On the player Lucia it held three kits: shoes `0xDC09F658`, tank top `0x18CD978D` and shorts `0xDAF6AC13`, the same three the game stores as her active outfit `0x9D26590D`. The head, skin and body shape (the ped's appearance) are not copied: `_COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION` copies those, and `_COPY_PED_OUTFIT_TO_COLLECTION` copies both.

### Reading the result

`_GET_ELEMENTS_OF_OUTFIT` returns the same items for its last argument 0 and 1, since none of them is hidden. Each element is 8 bytes, the kit hash in the low 4 bytes and its state in the high 4 bytes. A full outfit copy of the same ped contains every one of these items, plus the appearance items that only show with the argument 1.

### Replacement

A copy replaces the content of the collection: a second copy into the same collection leaves the same items once, and copying the appearance first leaves only the clothes.

### Failure

The result is false when the ped does not exist or the collection handle is -1. The collection comes from `_REQUEST_OUTFIT_COLLECTION` and must be given back with `_RELEASE_OUTFIT_COLLECTION`.

### Usage in game scripts

Scripts request a collection, fill it with this native from the player or a persistent character's ped, then store it with `_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT` under the outfit hash they want to remember (`0x9D26590D` for the active outfit), and release the collection. Others read its items with `_GET_ELEMENTS_OF_OUTFIT` to decide what the ped is wearing.

## Parameters
* **ped**: The ped whose worn outfit is copied, usually the player or a persistent character's ped.
* **outfitCollection**: Handle of an outfit collection obtained from _REQUEST_OUTFIT_COLLECTION. Its previous content is replaced.

## Return value
true when the outfit was copied, false when the ped or the collection is invalid.

## Examples
List the kits the player is wearing

```lua
local ped = PlayerPedId()
local collection = RequestOutfitCollection()
local copied = CopyPedBaseOutfitToCollection(ped, collection)
local buffer = NativeBuffer(32)
GetElementsOfOutfit(collection, buffer, 0)
local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
for i = 0, (count or 0) - 1 do
    print(('worn kit %08X'):format(Memory.ReadUInt(first + i * size)))
end
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E836B0",
 "calls": 39,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "copies the ped's appearance layers that fail the per-layer check and lack tag 0x16962b54, plus worn items, into an outfit collection; scripts: c=_REQUEST_OUTFIT_COLLECTION(); this(player,c); _COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT(jason,c,...) | blind second reading: _COPY_PED_APPEARANCE_TO_OUTFIT_COLLECTION"
}
```
