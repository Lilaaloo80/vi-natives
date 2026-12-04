---
ns: OBJECT
aliases: ["_SET_JOINT_BROKEN"]
confidence: rage.tools iter1-medium
---
## _SET_DRIVE_ARTICULATED_JOINT_UNLOCKED

```c
// 0x1A909A105245CF7D
void _SET_DRIVE_ARTICULATED_JOINT_UNLOCKED(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506700",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04506700->FUN_1445126d0: calls fragInst vfunc +0x450(0..0), validates joint (FUN_144e25680), wakes object, calls FUN_140b38f50(joint, 0) releasing drive; ecogroupfracking calls before _UNLATCH_OBJECT_JOINT. Sorts before SET_DRIVE_ARTICULATED_JOINT."
}
```
