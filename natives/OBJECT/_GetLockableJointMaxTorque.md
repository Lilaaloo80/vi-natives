---
ns: OBJECT
aliases: ["_GET_MOVABLE_JOINT_MAX_STRENGTH", "_GET_LOCKABLE_JOINT_MAX_STRENGTH"]
confidence: rage.tools iter2-medium
---
## _GET_LOCKABLE_JOINT_MAX_TORQUE

```c
// 0xCDAED99FBCB2B2F2
float _GET_LOCKABLE_JOINT_MAX_TORQUE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FFF00",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(entity, joint) -> float: validates the object joint (shared with _LATCH_OBJECT_JOINT) and returns abs(joint +0x188), the field _SET_DRIVE_ARTICULATED_JOINT_MAX_TORQUE writes; scripts raise it to 40 when below 40. Sorts before _GET_LOCKABLE_JOINT_STATE."
}
```
