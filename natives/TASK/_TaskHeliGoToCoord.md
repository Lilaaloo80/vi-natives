---
ns: TASK
confidence: rage.tools exe-ghidra-medium
---
## _TASK_HELI_GO_TO_COORD

```c
// 0x7A6DF518FE8F00DA
void _TASK_HELI_GO_TO_COORD(Vehicle heli, Vector3 coords, float heading);
```

## Parameters
* **heli**:
* **coords**:
* **heading**:

## Research
```json
{
 "rva": "0x044C6B40",
 "calls": 17,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "FUN_1444e40e0: builds a vehicle-AI goto task (50.0f at +0xd4) given via FUN_14054f830 (shared with TASK_VEHICLE_DRIVE_WANDER, TASK_HELI_CHASE callees); scripts pass a coord and entity heading on a heli"
}
```
