---
ns: MISC
aliases: ["_FORCE_APPLY_OUTFIT_COLLECTION_TO_PED"]
confidence: verified-medium
---
## _FORCE_APPLY_OUTFIT_FROM_COLLECTION_TO_PED

```c
// 0x445E49C55E96BD9E
BOOL _FORCE_APPLY_OUTFIT_FROM_COLLECTION_TO_PED(int collection, Any outfit, Ped ped, int flags);
```

Adds an item (a kit and its state) to an outfit collection on behalf of a ped, and returns true when both the collection and the ped are valid. It edits the collection, not the ped: the ped's own outfit does not change.

### What it changes

The item is inserted into the collection with the same rules as `_INSERT_OUTFIT_COLLECTION_ITEM`, resolved against the ped. In the game, a collection copied from a ped's base outfit with `_COPY_PED_BASE_OUTFIT_TO_COLLECTION` held three items; after the call with a hat kit it held four, and the ped was still not wearing the hat. To dress the ped, a script then copies the collection to a persistent-character outfit (`_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT`) or hands it to `_ADD_INVENTORY_ITEM_TO_PED`.

### The item

An item is one 64-bit value: the kit hash in the low 32 bits and the kit's state in the high 32 bits. A state of 0 is replaced by the kit's own default state (the base state for a hat, another one for a kit of a persistent character). A state that the kit does not have makes the item refused without an error. A kit the game does not know is refused the same way. Calling it twice with the same kit does not add the item twice. An item of 0 adds nothing; a script uses that form to run the collection through the same pass without adding anything.

### Return value

The result only says that the call reached the ped: it is true whenever the collection handle and the ped are valid, including when nothing was added. A collection handle of -1 or a missing ped gives false.

### Flags

Scripts pass 0 in most calls, and also 64, 128 and 142. Bit 7 (128) is tested by the handler; with a kit of a persistent character the collection came out the same with 0, 64, 128 and 142.

### Variant

`_FORCE_APPLY_OUTFIT_AND_OVERRIDES_FROM_COLLECTION_TO_PED` takes two more kits.

## Parameters
* **collection**: Handle of the outfit collection to edit, as returned by `_REQUEST_OUTFIT_COLLECTION`. -1 makes the call return false.
* **outfit**: The item to add: the kit hash in the low 32 bits and its state in the high 32 bits (0 for the kit's default state). 0 adds nothing.
* **ped**: The ped the item is resolved for. An entity that does not exist makes the call return false.
* **flags**: Option bits. Scripts pass 0, 64, 128 or 142; none of them changed the result of a kit added in the game.

## Return value
True when the collection and the ped are valid, even when no item was added; false otherwise.

## Examples
Add a hat to a copy of a ped's outfit

```lua
local ped = PlayerPedId()
local outfit = RequestOutfitCollection()
CopyPedBaseOutfitToCollection(ped, outfit)
local applied = ForceApplyOutfitFromCollectionToPed(outfit, 0xC90A98EF, ped, 0)
local buffer = NativeBuffer(32)
GetElementsOfOutfit(outfit, buffer, 0)
local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
local found = false
for i = 0, count - 1 do
    local kit = Memory.ReadUInt(first + i * size)
    print(('kit %08X'):format(kit))
    if (kit == 0xC90A98EF) then found = true end
end
ReleaseOutfitCollection(outfit)
```

## Research
```json
{
 "rva": "0x03E84630",
 "calls": 13,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Resolves ped, calls outfit-apply core (collection, ped, &outfit, 0, 0, flags; bit 0x80 by flags) walking outfit/kit tables. Scripts pass an outfit struct built from a per-character hash and PLAYER_PED_ID, flags 0 or 142. | blind second reading: _FORCE_APPLY_OUTFIT_COLLECTION_TO_PED"
}
```
