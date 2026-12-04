---
ns: PED
confidence: verified-medium
---
## _SET_OUTFIT_WETNESS_LEVEL

```c
// 0xF035151831499B64
void _SET_OUTFIT_WETNESS_LEVEL(Ped ped, float level);
```

Sets the wetness a ped's outfit should have; the level read by _GET_PED_WETNESS_LEVEL rises to it within about a third of a second and dries off slowly.

The value is a target. When it is higher than the current wetness, the current level jumps to it a few tenths of a second later (about 0.3 s); the value is not clamped, and 2.5 was kept as 2.5. When it is lower, the current level only drains slowly, by roughly 0.026 per second (1.0 fell to 0.96 in 1.5 s), so lowering the target does not dry the ped quickly. `CLEAR_PED_WETNESS` sets both the current level and the target to 0 at once.

Reading `_GET_PED_WETNESS_LEVEL` in the same tick as the call still returns the old value; wait a frame or more first.

This level is separate from the body wetness set by `_SET_PED_WETNESS_AMOUNT`, which `_GET_PED_WETNESS_AMOUNT` reads, and the effect on screen is small. Game scripts call it with 0 or 0.2 beside `_SET_OUTFIT_DIRT_LEVEL`, for example after a wash or when waking up in a motel.

## Parameters
* **ped**: The ped whose outfit wetness target is set.
* **level**: Target wetness of the outfit, 0.0 for dry and 1.0 for soaked; larger values are kept as they are.

## Examples
Make the outfit slightly wet and read the level back

```lua
local ped = PlayerPedId()
SetOutfitWetnessLevel(ped, 0.2)
Wait(1000)
print(('wetness level: %.2f'):format(GetPedWetnessLevel(ped)))
```

## Research
```json
{
 "rva": "0x04BD75C0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "estimate": "PED::_SET_OUTFIT_WETNESS_LEVEL",
 "estimate_confidence": "low",
 "estimate_evidence": "(ped,float): FUN_144be2720 stores the float at +0x3a8 of the sweat/wetness component (shared with _CLEAR_PED_SWEAT, CLEAR_PED_WETNESS, PERSCHAR dirt natives); scripts set 0 or 0.2 beside 0x93CA in grooming sequences."
}
```
