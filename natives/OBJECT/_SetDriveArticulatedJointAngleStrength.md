---
ns: OBJECT
confidence: rage.tools iter1-medium
---
## _SET_DRIVE_ARTICULATED_JOINT_ANGLE_STRENGTH

```c
// 0x2DE77B7763A8DBB0
void _SET_DRIVE_ARTICULATED_JOINT_ANGLE_STRENGTH(Entity p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x045065E0",
 "calls": 222,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x045065E0->FUN_144512850: validates articulated joint (FUN_144e25680/FUN_145219b70), wakes object (FUN_145218bf0), writes float>=0 to joint +0x18c (muscle angle strength); 222 calls default 500.0f beside 0xF5D6 (80.0f) before SET_DRIVE_ARTICULATED_JOINT."
}
```
