---
ns: VEHICLE
aliases: ["HIDE_VEHICLE_PART"]
confidence: rage.tools estimate low
---
## _RECORD_VEHICLE_DAMAGE_EVENT

```c
// 0x41281B362479E5A8
void _RECORD_VEHICLE_DAMAGE_EVENT(Vehicle p0, Any* p1, int p2, Any p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x02B79070",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: creates damage comp 0x15 if absent, builds a damage record from the script struct (+8) with int at +0x58, applies it on the path _SET_VEHICLE_PART_DAMAGE uses; only a native.cs wrapper; sorts _GET_VEHICLE_PART_RELATIVE_DAMAGE..REPAIR"
}
```
