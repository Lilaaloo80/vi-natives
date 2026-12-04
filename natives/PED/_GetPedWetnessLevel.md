---
ns: PED
confidence: verified-high
---
## _GET_PED_WETNESS_LEVEL

```c
// 0x0D0B08D30A857C71
float _GET_PED_WETNESS_LEVEL(Ped ped);
```

Returns how wet a ped's clothing is, as a float from 0.0 (dry) to 1.0 (soaked).

### Relation to the other wetness natives

- `_SET_OUTFIT_WETNESS_LEVEL` writes the value this native reads. The write is not instant: the new value shows up about 250 to 500 ms later, so wait before reading it back. Setting `_SET_OUTFIT_WETNESS_LEVEL` leaves `_GET_PED_WETNESS_AMOUNT` at 0.
- `_SET_PED_WETNESS_AMOUNT` (after `SET_PED_WETNESS_HEIGHT`) moves both values: right after setting 0.8 the level and the amount read back the same number (0.787).
- `CLEAR_PED_WETNESS` brings the level back to 0.0.

### Usage in game scripts

The scripts read it next to `_GET_PED_WETNESS_AMOUNT` to copy a ped's wetness onto another ped (the amount with `_SET_PED_WETNESS_AMOUNT`, the level with a sibling setter), and to read the persistent character's wetness. A ped that does not exist is skipped by the scripts before the call.

## Parameters
* **ped**: The ped whose clothing wetness to read.

## Return value
The clothing wetness level, 0.0 for dry clothes up to 1.0 for fully soaked ones.

## Examples
Read the clothing wetness after soaking the player's outfit

```lua
local ped = PlayerPedId()
SetOutfitWetnessLevel(ped, 0.6)
Wait(600)
local level = GetPedWetnessLevel(ped)
print(('Clothing wetness: %.2f'):format(level))
```

## Research
```json
{
 "rva": "0x04BCDC20",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "ped -> wetness component FUN_144e726b0 float +0x3a4; _GET_PED_WETNESS_AMOUNT (just before) returns max(+0x3a0, +0x3ac) of the same component; called next to CLEAR_PED_WETNESS; sorts after GET_PED_WETNESS_AMOUNT, before GET_PEDS_JACKER"
}
```
