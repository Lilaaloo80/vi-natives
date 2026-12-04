---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_LAW_IGNORE_VEHICLE

```c
// 0xA8021EF79500BB16
void _SET_LAW_IGNORE_VEHICLE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A90190",
 "calls": 30,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle AI component 0x30011 flags +0x14 bit 10, change notify 0x2a; twin bit 9 is _SET_IS_SCRIPT_CONTROLLED_VEHICLE, which scripts set 1 beside this 0. Sits between _SET_LANE_INDEX... and _SET_LEAVE_ENGINE_RUNNING. Noun guessed."
}
```
