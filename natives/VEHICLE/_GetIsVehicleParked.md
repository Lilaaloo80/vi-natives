---
ns: VEHICLE
confidence: rage.tools iter2-medium
---
## _GET_IS_VEHICLE_PARKED

```c
// 0x37092468DD860B52
BOOL _GET_IS_VEHICLE_PARKED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83AE0",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Component 0x30023 flags +0x10 bit1 (written by the _SET_VEHICLE_PARKED helper) or bit3; _IS_VEHICLE_GOING_BACKWARDS returns 0 on bit1; scripts wait for it or IS_VEHICLE_STOPPED. Window GROUNDED..STUCK"
}
```
