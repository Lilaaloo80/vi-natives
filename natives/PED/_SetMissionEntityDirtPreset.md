---
ns: PED
aliases: ["SET_MISSION_PED_TYPE"]
confidence: verified-medium
---
## _SET_MISSION_ENTITY_DIRT_PRESET

```c
// 0x895DCFB4698674C9
BOOL _SET_MISSION_ENTITY_DIRT_PRESET(Ped ped, int preset);
```

Sets the dirt shading value of a ped's outfit from a numbered preset and returns true when the preset exists.

The preset number is looked up in one of two tables of float values, chosen by a property of the ped; a number that is not in the table, or 300 and above, returns false and changes nothing.

### Presets seen on Lucia

Preset 115 gives 0.669, 141 gives 0.820, 162 gives 0.942, 167 gives 0.971, 172 gives 1.000, 177 gives 1.029, 182 gives 1.058, 187 gives 1.087, 192 gives 1.116, 197 gives 1.145 and 202 gives 1.174. The other table holds the same ids with values from 0.632 to 1.110.

### Notes

The value is kept (it was unchanged 500 ms after the call) and it can be read back from the ped's rendering data, but the change is not obvious on screen from a normal camera. No game script calls this native; the only reference is an unused wrapper.

## Parameters
* **ped**: The ped whose outfit receives the dirt preset.
* **preset**: Preset id (below 300). Known ids for the player are 115, 141, 162, 167, 172, 177, 182, 187, 192, 197 and 202.

## Return value
true when the preset exists and was applied, false otherwise (unknown preset, 300 or above, or no ped).

## Examples
Apply a dirt preset and check that it exists

```lua
local ped = PlayerPedId()
local applied = SetMissionEntityDirtPreset(ped, 115)
print(applied)
```

## Research
```json
{
 "rva": "0x03E90D90",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "PED::_SET_MISSION_ENTITY_DIRT_PRESET",
 "estimate_confidence": "low",
 "estimate_evidence": "needs preset < 300; looks a float up by preset in the same dirt table (per ped +0x294 bit 2) and writes it to the ped shader component +0x30 as 0xE872 does; true when found; native.cs wrapper only"
}
```
