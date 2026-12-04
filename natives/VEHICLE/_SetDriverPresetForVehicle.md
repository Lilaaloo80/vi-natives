---
ns: VEHICLE
aliases: ["_SET_DRIVER_AI_STATE"]
confidence: rage.tools iter1-medium
---
## _SET_DRIVER_PRESET_FOR_VEHICLE

```c
// 0xF695BB46F6B5FD33
void _SET_DRIVER_PRESET_FOR_VEHICLE(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C120",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C120->0x04aa5e90: checks presetIndex<33, resolves CVehicle AI comp (0x141155000), copies 0x1b0-byte tuning entry from 0x147c363c0 to comp+0xcc8 if +0xe78 differs; scripts pass 3/4/16/0. Window REQUEST_WEAPON_HIGH_DETAIL_MODEL..SET_PED_DROPS_INVENTORY_WEAPON."
}
```
