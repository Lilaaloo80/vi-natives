---
ns: OBJECT
aliases: ["_SET_DRIVE_ARTICULATED_JOINT_MAX_STRENGTH"]
confidence: rage.tools iter1-medium
---
## _SET_DRIVE_ARTICULATED_JOINT_MAX_TORQUE

```c
// 0x4EC4A0C4EDAF53C4
void _SET_DRIVE_ARTICULATED_JOINT_MAX_TORQUE(Entity p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04506640",
 "calls": 25,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04506640->FUN_1445127c0: validates articulated joint (FUN_144e25680/FUN_145219b70), wakes object, stores -value (sign-flipped float) at joint +0x188; 25 calls raise to 40.0f when getter 0xCDAE reads <40.0f. Sorts between _ANGLE_STRENGTH and _SPEED_STRENGTH."
}
```
