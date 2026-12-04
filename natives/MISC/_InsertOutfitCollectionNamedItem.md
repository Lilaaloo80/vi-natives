---
ns: MISC
aliases: ["_IS_PERSCHAR_WEARING_OUTFIT"]
confidence: verified-medium
---
## _INSERT_OUTFIT_COLLECTION_NAMED_ITEM

```c
// 0x3E3C457F9E0D201B
BOOL _INSERT_OUTFIT_COLLECTION_NAMED_ITEM(int collection, int name, Any model);
```

Adds a named outfit to an outfit collection, expanded for a given model: every item the outfit holds for that model is inserted. Returns true when items were added.

### Parameters in practice
- `collection`: a handle from `RequestOutfitCollection`.
- `name`: the hash of a named outfit (0xAE903C7C, 0x86886CB5 and 0x944207E0 are the ones scripts use). A single kit hash such as the shorts 0xDAF6AC13, an unknown hash or zero returns false and adds nothing.
- `model`: the model key of the character, as a full 64-bit value, not the 32-bit model hash. Lucia is 0x6B13B6B43F959856 and Jason 0xFBF1DAE41545B75D; their low halves (0x3F959856 and 0x1545B75D) are what `GetEntityModel` and `GetPerscharModelName` return in Lua, and those alone, or with another high half, are refused. The outfit is built from the kits of that model, so the same name gives 38 items with Lucia's key and 49 with Jason's.

### Result
The item count of the collection grows by the whole outfit (38 items for 0xAE903C7C with Lucia). Items for managed kits (body, head, hands, hair) are part of it but `GetElementsOfOutfit(collection, buffer, 0)` leaves them out (13 of the 38 stay visible); pass 1 to list all of them. Adding the same outfit again returns false and adds nothing.

### Notes
Scripts call it when an outfit hash has no included kits of its own, after trying `InsertOutfitCollectionItem` for each included kit, and some test the result before continuing. Release the collection with `ReleaseOutfitCollection`.

## Parameters
* **collection**: Handle of an outfit collection, from RequestOutfitCollection.
* **name**: Hash of the named outfit to insert.
* **model**: Full 64-bit model key of the character the outfit is built for (a 32-bit model hash is refused).

## Return value
True when the outfit's items were added to the collection; false when the name or the model is not known or the outfit is already in it.

## Examples
Fill a collection with a named outfit for Lucia

```lua
local lucia = 0x6B13B6B43F959856
local collection = RequestOutfitCollection()
print(InsertOutfitCollectionNamedItem(collection, 0xAE903C7C, lucia))
local buffer = NativeBuffer(16)
GetElementsOfOutfit(collection, buffer, 1)
local count = Memory.ReadScriptArray(buffer:ReadInt64(0))
print(('%d items in the collection'):format(count))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E82870",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "MISC::_INSERT_OUTFIT_COLLECTION_NAMED_ITEM",
 "estimate_confidence": "low",
 "estimate_evidence": "(collection, hash, model) -> bool: resolves the hash through the model's kit table (0x140dddf80) or the global one, builds the item key and calls 0x141d8e120 like 0x7022; scripts pass _GET_PERSCHAR_MODEL_NAME and test the result"
}
```
