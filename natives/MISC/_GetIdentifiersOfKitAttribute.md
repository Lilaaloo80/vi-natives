---
ns: MISC
aliases: ["_GET_IDENTIFIER_OF_KIT_ATTRIBUTE"]
confidence: verified-medium
---
## _GET_IDENTIFIERS_OF_KIT_ATTRIBUTE

```c
// 0xEE7226110FF2DCC4
BOOL _GET_IDENTIFIERS_OF_KIT_ATTRIBUTE(Any item, int attribute, Any* identifiers);
```

Reads the identifiers a kit lists under one attribute (for example the pedappearance tags of a garment) and writes them as an array of hashes.

### Item argument

The first argument is a packed kit item, not a plain kit hash: the kit hash in the low 32 bits and the kit's state hash in the high 32 bits (`item = (state << 32) | kit`). This is the 8-byte value the game stores in outfits and in the equipped-kit list of a ped. Any non-zero state works; a plain kit hash (state 0), 0 and an unknown kit return `false`.

### Attribute

The second argument is the joaat of the attribute name, case-insensitive. `pedappearance` is the one scripts use, and lists the appearance tags of the kit, which `_IS_PED_WEARING_ITEM_WITH_TAG` checks against. `style` also works and returned one identifier on a pair of shorts; unknown attributes return `false`.

### Output

The pointer receives a script array of 4-byte hashes. Read it right after the call with `Memory.ReadScriptArray(out:ReadInt64(0))`, which gives the count, the address of the first element and the element size (4). The array belongs to the game's script memory and is reclaimed soon after, so read it in the same tick.

### Results seen

On the kits a player ped wears, body parts such as feet, hands and hair list one identifier each, while garments list several (6 for shorts, 10 for a tank top, 7 for shoes). Kits such as eyes, teeth, brows or body shape return `false`. Every identifier returned for a worn kit is accepted by `IsPedWearingItemWithTag(ped, joaat('pedappearance'), identifier)`.

The identifier names are not known to the game's data in clear text; compare them as hashes.

## Parameters
* **item**: Packed kit item: kit hash in the low 32 bits, state hash (any non-zero hash, usually joaat('base')) in the high 32 bits.
* **attribute**: Hash of the attribute to read, joaat('pedappearance') for the appearance tags of the kit.
* **identifiers**: Pointer to a buffer that receives the script array of 4-byte identifier hashes.

## Return value
true when the kit exists and has the attribute; the identifiers are then written to the output array. false otherwise, and the array is left empty.

## Examples
List the appearance tags of every kit a ped wears

```lua
local ped = PlayerPedId()
local count, first, size = Memory.ReadScriptArray(GetEquippedItemKitDataForPed(ped))
for i = 0, count - 1 do
    local item = Memory.ReadInt64(first + i * size)
    local out = NativeBuffer(16)
    if GetIdentifiersOfKitAttribute(item, joaat('pedappearance'), out) then
        local n, ids, idSize = Memory.ReadScriptArray(out:ReadInt64(0))
        local list = {}
        for j = 0, n - 1 do
            list[#list + 1] = ('0x%08X'):format(Memory.ReadUInt(ids + j * idSize))
        end
        print(('kit 0x%08X: %s'):format(item & 0xFFFFFFFF, table.concat(list, ' ')))
    end
end
```

## Research
```json
{
 "rva": "0x03E85B00",
 "calls": 22,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "MISC::_GET_IDENTIFIERS_OF_KIT_ATTRIBUTE",
 "estimate_confidence": "low",
 "estimate_evidence": "(kit, attribute hash, &HashString[]) -> bool: kit attribute lookup 143e46150 plus 143e48f50 expansion fill the array. Scripts pass Hash(\"pedappearance\") and test items for swimwear/sunglasses."
}
```
