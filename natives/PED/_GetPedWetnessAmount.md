---
ns: PED
confidence: verified-high
---
## _GET_PED_WETNESS_AMOUNT

```c
// 0x4C68AA237855126A
float _GET_PED_WETNESS_AMOUNT(Ped ped);
```

Returns how wet a ped is, as a float where 0.0 is dry. It reads back the value set by _SET_PED_WETNESS_AMOUNT and falls to 0.0 after CLEAR_PED_WETNESS.

### Behaviour

- A dry ped reads `0.0`. After `SetPedWetnessHeight(ped, 1.0)` and `SetPedWetnessAmount(ped, 0.75)` the value reads back as `0.75`, then decreases slowly as the ped dries: about 0.736 one frame later, 0.723 after one second and 0.668 after three seconds.
- The value is not clamped to 1.0: setting 2.0 reads back 2.0.
- `ClearPedWetness` brings it back to `0.0`.
- In the tests the value matched `_GET_PED_WETNESS_LEVEL` for the same ped.

### How scripts use it

Game scripts compare the result with `0.5` to decide whether the player counts as wet (for example to change an animation or an item's state, or to reject a ped that is already soaked).

## Parameters
* **ped**: The ped whose wetness is read.

## Return value
The current wetness of the ped, `0.0` when dry and about `1.0` when fully wet.

## Examples
Tell whether the player is soaked

```lua
local ped = PlayerPedId()
SetPedWetnessHeight(ped, 1.0)
SetPedWetnessAmount(ped, 0.9)
local wetness = GetPedWetnessAmount(ped)
local soaked = wetness >= 0.5
print(('Wetness %.2f, soaked: %s'):format(wetness, tostring(soaked)))
```

## Research
```json
{
 "rva": "0x04BCDBA0",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "FUN_142145390 returns max(+0x3a0,+0x3ac) of component FUN_144e726b0, the floats _SET_PED_WETNESS_AMOUNT (FUN_144bdfe50) writes; sorts after GET_PED_TIME_OF_DEATH and before the 0x0D0B neighbour that reads +0x3a4"
}
```
