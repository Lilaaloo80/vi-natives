---
ns: PED
aliases: ["_SET_PED_WET_HEIGHT_RANGE"]
confidence: verified-descriptive
---
## _SET_PED_VISUAL_WETNESS_RANGE

```c
// 0x150500A642E44E63
void _SET_PED_VISUAL_WETNESS_RANGE(Ped ped, float min, float max);
```

Stores a minimum and a maximum in the ped's wetness data. It does not change the ped's wetness amount, and no visible change was seen from it.

### Behavior

The two floats are written as they are, without clamping, to a pair of fields kept next to the wetness amount of the ped (the same data `_SET_PED_WETNESS_AMOUNT`, `CLEAR_PED_WETNESS` and `_CLEAR_PED_SWEAT` use). Values below 0 or above 1 are accepted, and calling it with `0.0, 0.0` leaves the ped as it was before any call (the default state of the player).

The range is independent of the wetness amount: a ped soaked with `SET_PED_WETNESS_HEIGHT` and `_SET_PED_WETNESS_AMOUNT` keeps drying at the same pace whatever range is set, and the amount read back by `_GET_PED_WETNESS_AMOUNT` is not clamped to it. A close-up of a soaked player at night looked the same with the default range, with `0.8, 0.9` and with `-5.0, -4.0`, so what the game does with the range when it draws the ped is not known. The only game script that calls it passes `-0.24, 0.15` right after setting the health and the max health of a combat ped.

A ped that does not exist, or one with no wetness data, is ignored.

## Parameters
* **ped**: The ped whose visual wetness range is set.
* **min**: Lower bound of the range. Mission scripts pass -0.24.
* **max**: Upper bound of the range. Mission scripts pass 0.15.

## Examples
Give the player the visual wetness range a mission script gives its combat ped

```lua
local ped = PlayerPedId()
SetPedVisualWetnessRange(ped, -0.24, 0.15)
```

## Research
```json
{
 "rva": "0x04BDA9C0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Writes two floats to +0x388/+0x38c of the wetness/sweat/dirt component (shared with CLEAR_PED_WETNESS, _CLEAR_PED_SWEAT). One call with -0.24, 0.15 on a combat ped. | third blind reading agrees: _SET_PED_VERTICAL_WETNESS_RANGE"
}
```
