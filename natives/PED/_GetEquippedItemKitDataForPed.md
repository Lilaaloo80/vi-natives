---
ns: PED
aliases: ["_GET_EQUIPPED_KITS_FOR_PED"]
confidence: verified-medium
---
## _GET_EQUIPPED_ITEM_KIT_DATA_FOR_PED

```c
// 0x21657BA953693A3B
Any _GET_EQUIPPED_ITEM_KIT_DATA_FOR_PED(Ped ped);
```

Returns the list of item kits a ped currently wears (body, head, hair, skin, clothing...) as a script array of 16-byte elements.

### Reading the result

The result is the address of an array that belongs to the scripts' memory. A vi-scripting script reads it with `Memory.ReadScriptArray` in the same tick as the call: the game reclaims it afterwards.

### Element layout (16 bytes)

| Offset | Type | Content |
| --- | --- | --- |
| +0x00 | uint32 | Kit hash |
| +0x04 | uint32 | State hash: `joaat('base')` for plain body parts, another hash for items such as clothing |
| +0x08 | uint32 | Category hash, the `joaat` of the category name (`shoes`, `pants`, `hair`, `shorts`, `necklaces`...) |
| +0x0C | uint32 | A value shared by every element of one call; its meaning is unknown |

Scripts loop over the array and compare the category (offset +0x08) and the kit (offset +0x00) to find out whether a ped wears a given item.

### Notes

- The count changes with what the ped wears: the player wore 40 kits, then 39 after an outfit change.
- A non-human ped returned a single kit.
- Passing no valid ped was not tried; scripts only pass a ped they checked first.

## Parameters
* **ped**: The ped whose worn item kits are listed.

## Return value
A script array of the kits the ped wears, 16 bytes per element. Read it with `Memory.ReadScriptArray` right after the call.

## Examples
Find the shoes kit the player wears

```lua
local function equippedKits(ped)
    local count, first, size = Memory.ReadScriptArray(GetEquippedItemKitDataForPed(ped))
    local kits = {}
    for i = 0, (count or 0) - 1 do
        local address = first + i * size
        kits[#kits + 1] = {
            kit = Memory.ReadUInt(address),
            state = Memory.ReadUInt(address + 4),
            category = Memory.ReadUInt(address + 8),
        }
    end
    return kits
end

local kits = equippedKits(PlayerPedId())
print(('The player wears %d kits'):format(#kits))
for _, entry in ipairs(kits) do
    if entry.category == joaat('shoes') then
        print(('Shoes kit 0x%08X, state 0x%08X'):format(entry.kit, entry.state))
    end
end
```

## Research
```json
{
 "rva": "0x03E85540",
 "calls": 84,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Resolves ped, reads its appearance component (+0x9c) list at +0x160 and returns an ItemKitData[] (class 0x6DDABCF4A2420781); 85 call sites foreach it for PLAYER_PED_ID; beside _GET_EQUIPPED_OUTFIT_FOR_PED. | adjudicated (B)"
}
```
