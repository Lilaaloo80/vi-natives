---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_BOARD_VEHICLE

```c
// 0x7C8340831AC2E852
void _TASK_BOARD_VEHICLE(Ped p0, Vehicle p1, int p2, int p3, float p4, int p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x04BF9CB0",
 "calls": 4,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "0x04BF9CB0->0x1459bab00 resolves vehicle, builds boarding task (flag 0x200000) and submits ScriptTaskTypes::SCRIPT_TASK_BOARD_VEHICLE (0xf) via 0x141a5f680; exact match to RDR3 community TASK::_TASK_BOARD_VEHICLE (8/0 cells); compoundkoltdocks.cs:4964, lifeguardtower.cs:21125."
}
```
