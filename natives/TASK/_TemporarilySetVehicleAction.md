---
ns: TASK
confidence: rage.tools estimate low
---
## _TEMPORARILY_SET_VEHICLE_ACTION

```c
// 0xCFA56EAFB3B46504
void _TEMPORARILY_SET_VEHICLE_ACTION(Vehicle p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044CB2A0",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: unless the vehicle AI already runs task 0x239, allocates it with {temp action 0x26, duration (-1 or >0), 7} and the bool at +0x2DD, like TASK_VEHICLE_TEMP_ACTION on the vehicle itself; convoy script passes 2000/3000 ms. Action 0x26 unknown."
}
```
