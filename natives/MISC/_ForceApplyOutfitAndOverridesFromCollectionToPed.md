---
ns: MISC
aliases: ["_FORCE_APPLY_OUTFIT_COLLECTION_TO_PED_WITH_OVERRIDES"]
confidence: verified-medium
---
## _FORCE_APPLY_OUTFIT_AND_OVERRIDES_FROM_COLLECTION_TO_PED

```c
// 0xE8D8030504D180D3
BOOL _FORCE_APPLY_OUTFIT_AND_OVERRIDES_FROM_COLLECTION_TO_PED(int collection, Any outfit, Ped ped, Any override1, Any override2, int flags);
```

Adds an item (a kit and its state) to an outfit collection on behalf of a ped, like `_FORCE_APPLY_OUTFIT_FROM_COLLECTION_TO_PED`, with two extra kit values that scripts take from the ped's configuration. It edits the collection, not the ped.

### The item

The item part behaves exactly like the four-argument form. The item is one 64-bit value, the kit hash in the low 32 bits and the state in the high 32 bits; a state of 0 becomes the kit's own default state, an unknown kit or a state the kit does not have is refused without an error, and an item of 0 adds nothing. A collection copied from a ped's base outfit held three items, and after the call with a hat kit it held four while the ped was not wearing the hat.

### The two extra values

Scripts build each of them as a kit with state 0, from two kit hashes stored in a ped's configuration, and pass 128 as the flags (160 when one of those kits carries a `pedappearance` tag, in which case the first one is dropped and replaced by 0). In the game, passing a hat, a persistent-character kit, a feet kit, the hair kit, or kits already in the collection as these two values changed nothing in the collection, with flags 0, 128 and 160. Their effect was not observed.

### Return value

True whenever the collection handle and the ped are valid, including when nothing was added. A collection handle of -1 or a missing ped gives false.

### Variant

`_FORCE_APPLY_OUTFIT_FROM_COLLECTION_TO_PED` is the same call without the two extra values.

## Parameters
* **collection**: Handle of the outfit collection to edit, as returned by `_REQUEST_OUTFIT_COLLECTION`. -1 makes the call return false.
* **outfit**: The item to add: the kit hash in the low 32 bits and its state in the high 32 bits (0 for the kit's default state). 0 adds nothing.
* **ped**: The ped the item is resolved for. An entity that does not exist makes the call return false.
* **override1**: First extra kit value, a kit with its state; scripts pass the kit stored in the ped's configuration, or 0. No effect on the collection was observed.
* **override2**: Second extra kit value, same form as `override1`. No effect on the collection was observed.
* **flags**: Option bits. Scripts pass 128, or 160 when one of the extra kits carries a `pedappearance` tag.

## Return value
True when the collection and the ped are valid, even when no item was added; false otherwise.

## Examples
Add a hat to a copy of a ped's outfit

```lua
local ped = PlayerPedId()
local outfit = RequestOutfitCollection()
CopyPedBaseOutfitToCollection(ped, outfit)
local applied = ForceApplyOutfitAndOverridesFromCollectionToPed(outfit, 0xC90A98EF, ped, 0, 0, 128)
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
 "rva": "0x03E845B0",
 "calls": 1,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "Resolves ped, then the same large outfit-apply core as 445E (collection, ped, &outfit, &p4, &p5, flags) with two extra hash pairs; shared.cs picks between this and 445E. Must sort before 445E. | blind second reading: _FORCE_APPLY_OUTFIT_COLLECTION_TO_PED_WITH_ITEMS"
}
```
