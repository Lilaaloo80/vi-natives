---
ns: PED
aliases: ["_START_PED_ATTACHED_EFFECTS"]
confidence: verified-descriptive
---
## _START_PED_WETNESS_EFFECT

```c
// 0x44AA727631184CF8
void _START_PED_WETNESS_EFFECT(Ped ped);
```

Re-applies the ped's current wetness values to its shader entries. No change to the wetness readings or to the player's look was observed.

### Behaviour

The native walks the ped's shader entry list and writes the float stored at +0x138 of the wetness shader entry to each. It does not change what `GetPedWetnessAmount` or `GetPedWetnessLevel` return.

On the player, screenshots taken with the amount at 1.0, with and without this call, looked the same: the wet skin and clothes came from `SetPedWetnessHeight` and `SetPedWetnessAmount`. Scripts call it right after setting the height and amount to 1.0 (crop dusting, stunt plane), so treat it as a refresh to call after changing the wetness, not as something that wets a ped by itself.

## Parameters
* **ped**: The ped whose wetness shader entries are refreshed.

## Examples
Soak a ped and refresh the wetness effect

```lua
local ped = PlayerPedId()
SetPedWetnessHeight(ped, 1.0)
SetPedWetnessAmount(ped, 1.0)
SetPedWetnessFadeTarget(ped, 1.0)
StartPedWetnessEffect(ped)
```

## Research
```json
{
 "rva": "0x04BDC310",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "FUN_144bde840: ped component 0x49 (shared with CLEAR_PED_WETNESS) walks the shader entry list and writes the float at +0x138 to each. Called beside SET_PED_WETNESS_HEIGHT/_SET_PED_WETNESS_AMOUNT 1.0 in crop dusting and a stunt plane. | blind second reading: _START_PED_WEAPON_WETNESS"
}
```
