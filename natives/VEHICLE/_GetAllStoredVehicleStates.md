---
ns: VEHICLE
aliases: ["_GET_ALL_SPAWNABLE_VEHICLE_ITEMS", "_GET_ALL_SPAWNABLE_VEHICLE_SETUPS"]
confidence: rage.tools iter2-medium
---
## _GET_ALL_STORED_VEHICLE_STATES

```c
// 0xFDD11D31045E5532
void _GET_ALL_STORED_VEHICLE_STATES(Any* p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A81B40",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Walks stored vehicle-state list 14a4b9c2c/30 (_ADD_VEHICLE_TO_STORED_STATES appends); fills a script array with record ids (+0x10) passing, or with p1 failing, the owner check of _RELEASE_KEPT_VEHICLE_STATE. Sorts after _GET_ALL_MATCHING_VOLUMES."
}
```
