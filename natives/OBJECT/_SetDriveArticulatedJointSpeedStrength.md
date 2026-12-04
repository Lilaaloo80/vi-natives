---
ns: OBJECT
confidence: rage.tools iter1-medium
---
## _SET_DRIVE_ARTICULATED_JOINT_SPEED_STRENGTH

```c
// 0xF5D69687CA910266
void _SET_DRIVE_ARTICULATED_JOINT_SPEED_STRENGTH(Entity p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x045066A0",
 "calls": 224,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x045066A0->FUN_144512730: validates articulated joint (FUN_144e25680/FUN_145219b70), wakes object, writes float>=0 to joint +0x190 (muscle speed strength); setter twin of 0x1BBAD5B14554E7F0; 224 calls default 80.0f beside 0x2DE7 before SET_DRIVE_ARTICULATED_JOINT."
}
```
