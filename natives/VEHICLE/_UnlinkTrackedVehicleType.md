---
ns: VEHICLE
aliases: ["SET_DEBUG_CAM_MODE", "_UNLINK_PED_GROUP"]
confidence: rage.tools estimate low
---
## _UNLINK_TRACKED_VEHICLE_TYPE

```c
// 0x9B1C7A04C6E4296C
void _UNLINK_TRACKED_VEHICLE_TYPE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD9AF0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: if the id is in active vehicle list 0x1492e1dc0, walks vehicle pool 0x1499ab290 and clears the id from each vehicle (140d36190/360e0, same 1408b9250 test as 0x97C5), then removes it. Vehicle twin of 0xC846 in Method_5."
}
```
