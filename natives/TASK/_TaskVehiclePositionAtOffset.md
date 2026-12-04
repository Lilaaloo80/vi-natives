---
ns: TASK
aliases: ["_TASK_VEHICLE_RAM"]
confidence: rage.tools estimate low
---
## _TASK_VEHICLE_POSITION_AT_OFFSET

```c
// 0x8D23E81F25D0258C
void _TASK_VEHICLE_POSITION_AT_OFFSET(Ped p0, Vehicle p1, Entity p2, int p3, int p4, int p5, float p6, float p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x044C9D80",
 "calls": 30,
 "arg_cells": 11,
 "return_cells": 0,
 "evidence": "LOW: TASK_VEHICLE_MISSION builder with mission 0x1B fixed, then task 0x1FB fields +0x26A/+0x26C/+0x258/+0x260; scripts target the player's vehicle, style 0x104083, (2.0,1.5)/(2.0,-8.0). Between _PICK_UP_PED and _REMAIN_NEAR."
}
```
