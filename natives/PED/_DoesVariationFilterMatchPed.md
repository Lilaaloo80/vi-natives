---
ns: PED
confidence: verified-medium
---
## _DOES_VARIATION_FILTER_MATCH_PED

```c
// 0x648EE3CB2A7716DB
BOOL _DOES_VARIATION_FILTER_MATCH_PED(Ped ped, Any filter);
```

Tests a ped against a variation filter, a small structure that can require a gender, a ped category, a size index and item tags, and returns whether the ped's model information satisfies it.

### The filter

The second argument is the address of a structure in memory (a `NativeBuffer` address in vi-scripting), not a value. The game's scripts build it as a `PedFilter` object. Layout, read from the game's code:

| Offset | Type | Meaning |
| --- | --- | --- |
| `0x08` | int | Gender: `0` male, `1` female, anything else (scripts use `-1`) does not restrict |
| `0x0C` | int | Category from `1` to `5`; any other value (scripts leave `0`) does not restrict |
| `0x10` | int | Index from `0` to `4`; any other value (scripts use `-1`) does not restrict |
| `0x18`, `0x20`, `0x28` | pointer | Three optional script arrays of hashes (tags); `0` for none. An array holds its count at `+0x08`, its element stride at `+0x10` and its elements from `+0x28` |

The game's code gathers all of these into one query and compares it with the ped's model information.

### Observed

Both playable characters matched category `3` and index `2` and none of the other categories or indexes. A tag array holding a tag the scripts use (`shouter`) and one holding a made-up tag matched neither character; a ped that carries one of the tags was not found, so the tag lists are described from the game's code only.

Scripts call it with a filter whose gender is the opposite of `IsPedMale` (female is `1`) and the tag `shouter`.

A null ped returns false.

## Parameters
* **ped**: The ped whose model information is tested.
* **filter**: Address of the filter structure described above.

## Return value
true when the ped's model information satisfies the filter, false otherwise.

## Examples
Tell whether a ped is matched by a male or a female filter

```lua
local function pedMatchesGender(ped, gender)
    local filter = NativeBuffer(0x40)
    filter:WriteInt(0x8, gender)
    filter:WriteInt(0xC, 0)
    filter:WriteInt(0x10, -1)
    return DoesVariationFilterMatchPed(ped, filter.address)
end

local ped = PlayerPedId()
local maleFilter = pedMatchesGender(ped, 0)
local femaleFilter = pedMatchesGender(ped, 1)
print(('male filter %s, female filter %s'):format(tostring(maleFilter), tostring(femaleFilter)))
```

## Research
```json
{
 "rva": "0x04BC9980",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "PED::_DOES_VARIATION_FILTER_MATCH_PED",
 "estimate_confidence": "low",
 "estimate_evidence": "builds a query from a script struct (+8 gender 0/1, +0xc enum 1..5, +0x10 index, hash lists +0x18/+0x20/+0x28) and tests the ped's info against it; scripts fill gender from IS_PED_MALE and tags like 'shouter'"
}
```
