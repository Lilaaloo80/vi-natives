---
ns: TASK
aliases: ["_TASK_FORCE_MOVE_TARGET_COORD"]
confidence: rage.tools exe-ghidra-medium
---
## _TASK_FORCE_SHOOT_AT_COORD_WHILE_AIMING

```c
// 0xF3B516B4BECDC0B1
void _TASK_FORCE_SHOOT_AT_COORD_WHILE_AIMING(Ped p0, Vector3 coords, int duration, int firingPattern, BOOL p4);
```

## Parameters
* **p0**:
* **coords**:
* **duration**:
* **firingPattern**:
* **p4**:

## Research
```json
{
 "rva": "0x044C59B0",
 "calls": 1,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "FUN_1444e7950: coord twin of 0xCE08 (same callees only): finds aiming task 0x152 and retargets it to a coord; storyhubs calls it only while _IS_PED_AIMING; FIRE would sort before TASK_FORCE_MOTION_STATE"
}
```
