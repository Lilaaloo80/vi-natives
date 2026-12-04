---
ns: PED
confidence: verified-high
---
## _SET_PED_WETNESS_FADE_TARGET

```c
// 0xFD9C071918446FC4
void _SET_PED_WETNESS_FADE_TARGET(Ped ped, float value);
```

Sets the ped's wetness level, the value read by GetPedWetnessLevel, without changing the wetness amount.

### Behaviour

Only the wetness level field is written, the same field `SetPedWetnessAmount` also sets. After the call `GetPedWetnessLevel` returns the new value (0.0, 0.25, 1.0 and 5.0 were read back unchanged, so nothing clamps it) while `GetPedWetnessAmount` keeps its previous value. The level also falls slowly by itself: 5.0 read 4.93 after 60 frames.

On its own it produced no visible change on the player in a test; the visible wetness comes from `SetPedWetnessHeight` and `SetPedWetnessAmount`. Scripts call it with 1.0 beside those two when soaking a ped, and with 0 when drying one.

## Parameters
* **ped**: The ped whose wetness level is set.
* **value**: The wetness level, 0.0 for dry, 1.0 for wet. Not clamped.

## Examples
Set the level apart from the amount

```lua
local ped = PlayerPedId()
SetPedWetnessAmount(ped, 0.8)
SetPedWetnessFadeTarget(ped, 0.25)
print(('amount %.2f, level %.2f'):format(GetPedWetnessAmount(ped), GetPedWetnessLevel(ped)))
```

## Research
```json
{
 "rva": "0x04BDABB0",
 "calls": 20,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Wetness component +0x3a4 = float, one of the fields _SET_PED_WETNESS_AMOUNT writes. Scripts set 1.0 beside SET_PED_WETNESS_HEIGHT(1.0)/_SET_PED_WETNESS_AMOUNT(1.0), and 0 when clearing. | blind second reading: _SET_PED_WETNESS_FADE_SPEED"
}
```
