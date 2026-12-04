---
ns: TASK
aliases: ["_TASK_VEHICLE_GOTO_CRUISE"]
confidence: rage.tools exe-ghidra-medium
---
## _TASK_VEHICLE_GO_TO_POINT

```c
// 0xA6DB2A5168DC59AD
void _TASK_VEHICLE_GO_TO_POINT(Entity p0, Entity p1, Vector3 coords, Hash drivingStyle);
```

## Parameters
* **p0**:
* **p1**:
* **coords**:
* **drivingStyle**:

## Research
```json
{
 "rva": "0x044C97F0",
 "calls": 3,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "FUN_1444d9330 -> DRIVE_TO_DESTINATION builder with mode 1, default speed, radii 20/4; scripts pass a coord 15 m ahead of the vehicle or a stored point, with style 0x104083"
}
```
