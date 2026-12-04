---
ns: VEHICLE
confidence: rage.tools exe-ghidra-official
---
## SET_BOAT_IGNORE_LAND_PROBES

```c
// 0x5CFCF7E3AD0088ED
void SET_BOAT_IGNORE_LAND_PROBES(Vehicle p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8E6E0",
 "calls": 37,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(vehicle,bool): boat component (TASK_BOAT_MISSION-shared) +0x7e8 bit 7 = bool when the model is a boat; always called with SET_BOAT_ANCHOR(veh,1); the only official name in the one-handler window, cells match."
}
```
