---
ns: VEHICLE
aliases: ["_UPDATE_PERSISTENT_VEHICLE_RECORD"]
confidence: rage.tools iter2-medium
---
## _UPDATE_KEPT_VEHICLE_STATE

```c
// 0x2D38D84FA78DE555
BOOL _UPDATE_KEPT_VEHICLE_STATE(Vehicle p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A96C00",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "(veh,id,bool): sets/clears the record's detailed bits (refused past 50, returns 0), then re-stores the vehicle into record id via the _STORE_VEHICLE_STATE fill; story re-adds on failure. KEPT as in _RELEASE_KEPT_VEHICLE_STATE."
}
```
