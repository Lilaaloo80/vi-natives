---
ns: VEHICLE
aliases: ["_GET_SAFE_POSITION_NEAR_VEHICLE_ASYNC"]
confidence: rage.tools estimate low
---
## _GET_RESULT_OF_VEHICLE_QUERY_ASYNC

```c
// 0xD4FDD90280068F62
Any _GET_RESULT_OF_VEHICLE_QUERY_ASYNC(Vehicle p0, int p1, BOOL p2, BOOL p3, Any p4, int p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x04A85B50",
 "calls": 14,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "LOW: async: starts task 14582fbd0 from manager entry 0x83E22DA82B9AC644 with vehicle, index 0/1, two bools; scripts await and read a Vector3-sized result f_8. What is computed is unknown; window GetRandomVehicleInXyArea<x<GetSegment."
}
```
