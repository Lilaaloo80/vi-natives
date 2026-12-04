---
ns: PED
confidence: verified-medium
---
## _SET_PED_HAIR_WETNESS

```c
// 0x10128FD6A87EE4A5
void _SET_PED_HAIR_WETNESS(Ped ped, float amount);
```

Sets how wet a ped's hair looks, from 0 (dry) to 1 (soaking). The value is clamped to that range and stays until it is set again.

### Behavior

The value is stored in the ped's shader blend data, as both the current and the target wetness, so it applies at once and does not fade by itself. Values above 1 are clamped to 1 and negative values to 0.

### Independent from the body wetness

It is separate from `SetPedWetnessAmount`, `SetPedWetnessHeight` and `ClearPedWetness`: those do not read or reset it. Call `SetPedHairWetness(ped, 0.0)` yourself to dry the hair. Game scripts do this next to `ClearPedWetness`, `ClearPedEnvDirt` and `ClearPedSweat` when they clean a ped, and set it to 1.0 together with `SetPedSweat(ped, 1.0)` for a soaked look.

### Notes

Nothing happens if the ped has no such shader data. In a dark scene the effect on the hair was hard to tell apart from the dry hair on screenshots.

## Parameters
* **ped**: The ped whose hair wetness is set.
* **amount**: Hair wetness from 0.0 (dry) to 1.0 (fully wet). Values outside this range are clamped.

## Examples
Make the player's hair three-quarters wet

```lua
local ped = PlayerPedId()
SetPedHairWetness(ped, 0.75)
```

## Research
```json
{
 "rva": "0x04BD9040",
 "calls": 37,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped,float): FUN_145e8ed30 applies the value through the shader-blend helpers on component FUN_144f12500 (+0x970/+0x974, shared with RESURRECT_PED/APPLY_PED_BLOOD_DAMAGE_BY_ZONE); scripts pair it with SET_PED_SWEAT(1.0) and set 0 beside CLEAR_PED_WETNESS/_CLEAR_PED_SWEAT. Hair noun guessed. | third blind reading agrees: _SET_PED_HAIR_WETNESS"
}
```
