---
ns: TASK
confidence: rage.tools estimate low
---
## _SET_SCRIPTED_VEHICLE_CHASE_PARAMS

```c
// 0xA012FE5FF833DC7F
void _SET_SCRIPTED_VEHICLE_CHASE_PARAMS(Vehicle p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044C3C40",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: vehicle's task 0x1f1 (the chase task _SET_PED_VEHICLE_CHASE_IDEAL_PURSUIT_DISTANCE writes) gets flag 0x2000, int +0x920 (if !=0) and float +0x924 (if >0). Called (veh,2500,30.0) beside chase/racing setters."
}
```
