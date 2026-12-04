---
ns: VEHICLE
aliases: ["_ADD_VEHICLE_DATA_PRESET", "_ADD_ITEM_TO_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _ADD_MOD_ITEM_TO_VEHICLE

```c
// 0xF8D9720AB9633C40
void _ADD_MOD_ITEM_TO_VEHICLE(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7E390",
 "calls": 83,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Looks the hash up in mod item table DAT_14ab83eb8 (+0x19 enabled), checks it against vehicle comp 0x1E via 143d1e9b0, updates its list +0x290; twin of _REMOVE_MOD_ITEM_FROM_VEHICLE (same table/comp). Sorts _ADD_FISHING_HOTSPOT < x < _ADD_OBJECT_*."
}
```
