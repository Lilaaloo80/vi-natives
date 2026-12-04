---
ns: MISC
confidence: verified-medium
---
## _GET_EXPANDED_KIT_HASHES

```c
// 0x8A7A172421D89484
Any _GET_EXPANDED_KIT_HASHES(int kitTable, int kit);
```

Returns the list of state hashes a clothing or appearance kit offers, as a script array of hashes, or 0 when the kit has none or does not exist.

### Result

The return value is the address of a script array of 4-byte hashes. Read it in the same tick with `Memory.ReadScriptArray`, which gives the count, the address of the first element and the element size (4). The game reclaims the array once the script yields, and the next array a native makes takes its place: copy what you need before calling another native that returns an array.

The hashes are the kit's states. `joaat('base')` (`0x44E21C90`) is the usual one; some kits list a second or third state next to it, and a few list only their own (a pair of shoes listed only `0x1E2F0834`). The state a ped wears is usually in the list, but not always: a kit worn in state `0x6E40CCF6` listed only `base`.

### Kits that return 0

A hash that is not a kit returns 0. So do many kits that describe the body rather than clothes: heads, eyes, teeth, hands, feet and the body-shape override kit all returned 0 on a worn character, while brows, lashes, hair, a shirt, shorts and shoes returned one to three hashes. Treat 0 and an empty list the same way.

### Use in game scripts

Scripts pass `0` and a kit hash, then loop the array. One script checks whether a wanted state is in the list and falls back to `base` when it is not; another looks for one particular state of a hat kit.

## Parameters
* **kitTable**: Which kit table to search. Every call in the game scripts passes 0.
* **kit**: Hash of the kit, as returned by `GetEquippedItemKitDataForPed` or read from an outfit.

## Return value
The address of a script array of state hashes, or 0 when the kit is unknown or offers none.

## Examples
List the states offered by each kit a ped wears

```lua
local function kitStates(kit)
    local count, first, size = Memory.ReadScriptArray(GetExpandedKitHashes(0, kit))
    local states = {}
    for i = 0, (count or 0) - 1 do
        states[#states + 1] = string.unpack('<I4', Memory.ReadBytes(first + i * size, 4))
    end
    return states
end

local count, first, size = Memory.ReadScriptArray(GetEquippedItemKitDataForPed(PlayerPedId()))
local kits = {}
for i = 0, count - 1 do
    kits[#kits + 1] = string.unpack('<I4', Memory.ReadBytes(first + i * size, 4))
end
for _, kit in ipairs(kits) do
    local states = kitStates(kit)
    if #states > 0 then
        print(('%08X offers %d state(s), the first is %08X'):format(kit, #states, states[1]))
    end
end
```

## Research
```json
{
 "rva": "0x03E856A0",
 "calls": 60,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "MISC::_GET_EXPANDED_KIT_HASHES",
 "estimate_confidence": "low",
 "estimate_evidence": "(db, kit hash) -> HashString[] (class 0xFB9ED3D410EDB0D9): kit lookup 140065fb0, gathers up to 0x28 hashes with attribute expansion; scripts call with (0, kit) and loop the array."
}
```
