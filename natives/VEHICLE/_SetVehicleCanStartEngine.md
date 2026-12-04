---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CAN_STALL"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_CAN_START_ENGINE

```c
// 0x04EAE2A0D72C38BF
void _SET_VEHICLE_CAN_START_ENGINE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A92570",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: +0x9c record +0x10 bit 0 = !toggle; 0 passed with SET_VEHICLE_UNDRIVEABLE, doors locked, engine off; 1 passed with KEEP_ENGINE_ON_WHEN_ABANDONED. Sorts CAN_PULL_OVER..CAN_USE_TARGETING."
}
```
