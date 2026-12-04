---
ns: VEHICLE
aliases: ["_GET_TRACKED_ITEM_FLAG", "_GET_SPORTS_PED_RECORD_FLAG"]
confidence: rage.tools iter2-medium
---
## _GET_STORED_VEHICLE_STATE_DETAILED

```c
// 0xD5388D88F2465FEB
BOOL _GET_STORED_VEHICLE_STATE_DETAILED(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A85E80",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW noun: finds record id in stored vehicle-state list 14a4b9c2c/30, returns bit 2 of byte +8, the full-mask bits (0xfc) 0xBEDB sets and _ADD_VEHICLE_TO_STORED_STATES(veh,1) uses; story reads it before 0xBEDB(id,0/1)."
}
```
