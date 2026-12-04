---
ns: VEHICLE
aliases: ["_GET_DATA_FOR_VEHICLE_MOD_ITEM"]
confidence: rage.tools estimate low
---
## _GET_DEPENDENT_PARTS_FOR_VEHICLE_MOD_ITEM

```c
// 0xD41444646B7800A2
BOOL _GET_DEPENDENT_PARTS_FOR_VEHICLE_MOD_ITEM(Vehicle p0, Hash p1, Any* p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04BF3E50",
 "calls": 6,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: finds the mod item (table 0x14ab83eb8, +0x19 enabled), matches its child lists against the vehicle's part table and fills two index arrays (max 20); shared.cs rejects the item if any index is set in a part mask. Window TRACK_TIME<x<DISPATCH"
}
```
