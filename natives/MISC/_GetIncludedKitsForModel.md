---
ns: MISC
confidence: verified-medium
---
## _GET_INCLUDED_KITS_FOR_MODEL

```c
// 0x417DA746507A12C5
BOOL _GET_INCLUDED_KITS_FOR_MODEL(int outfit, Any model, Any* kits);
```

Gives the kits that an outfit id includes for a ped model, as an array of packed kit items (kit and state), or false when the outfit has none for that model.

### Arguments

The first argument is an outfit id, the hash scripts take from the game's item data (for example the id attached to a clothing item). It is not the outfit hash of a persistent character such as the one `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH` returns: that value returns `false`. The second argument is a ped model hash, usually `GetEntityModel(ped)` or the model a persistent character uses. 0 for either argument returns `false`, and so does an outfit id the game does not know.

### Output

The pointer receives a script array of packed kit items, 8 bytes each: the kit hash in the low 32 bits and its state hash (`joaat('base')` in every case seen) in the high 32 bits. Read it right after the call with `Memory.ReadScriptArray(out:ReadInt64(0))`; the array is reclaimed soon after. The kit in each item exists (`_DOES_KIT_EXIST` is true), which is why scripts call it on each element before using it. The packed items can be passed to `_GET_IDENTIFIERS_OF_KIT_ATTRIBUTE` and `_GET_INCLUDED_ITEMS_OF_KIT`.

### Results seen

Outfit `0x8806044F` gives one kit (`0x1F9F4954`) for the Lucia and the Jason models alike. Outfits `0x0F893530`, `0x30808F68` and `0x4C110104` each give five kits, one per category, with different kit hashes in each outfit but the same five categories (`0x435C1AA9`, `0xBD42380E`, `0x670E0AE9`, `0x9B1A6338`, `0x01FE84EE`). None of these kits was worn by the player at the time. `0x4BDD4939` and `0x5D61BA5B` returned `false` for the player model.

Scripts use the result to build a clothing collection for a character or to compare the worn kits with an outfit.

## Parameters
* **outfit**: Outfit id from the game's item data; 0 or an unknown id returns false.
* **model**: Hash of the ped model to resolve the outfit for, usually GetEntityModel(ped).
* **kits**: Pointer to a buffer that receives the script array of packed kit items (8 bytes: kit hash, then state hash).

## Return value
true when the outfit includes kits for the model; the kits are then written to the output array. false otherwise.

## Examples
List the kits of an outfit for the player's model

```lua
local ped = PlayerPedId()
local out = NativeBuffer(16)
if GetIncludedKitsForModel(0x8806044F, GetEntityModel(ped), out) then
    local count, first, size = Memory.ReadScriptArray(out:ReadInt64(0))
    for i = 0, count - 1 do
        local kit = Memory.ReadUInt(first + i * size)
        print(('kit 0x%08X exists: %s'):format(kit, tostring(DoesKitExist(0, kit))))
    end
end
```

## Research
```json
{
 "rva": "0x03E85BC0",
 "calls": 45,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(hash, model, &out) -> bool: 140dddf80 maps the hash through the ped model's archetype (+0x99 type 6, +0x21c) table DAT_1478a9640, then outfit table 143e479a0 (DAT_14ab56730) and builds a script array of class 0xACDBF465B568F414 (IncludedKit); callers pass GET_ENTITY_MODEL or _GET_PERSCHAR_MODEL_NAME and test each element with _DOES_KIT_EXIST; GET_INC sorts before GET_INDEXED_ITEM_IN_ITEMSET"
}
```
