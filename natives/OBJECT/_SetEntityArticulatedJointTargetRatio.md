---
ns: OBJECT
aliases: ["_SET_ENTITY_ARTICULATED_JOINT_TARGET"]
confidence: rage.tools iter2-medium
---
## _SET_ENTITY_ARTICULATED_JOINT_TARGET_RATIO

```c
// 0xD83F573FD2C90F1C
void _SET_ENTITY_ARTICULATED_JOINT_TARGET_RATIO(Entity p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x045067D0",
 "calls": 69,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(entity, joint, float): same joint checks as the drive setters, sets the joint target via 140b38ae0(e,joint,v,1) and queues a pose update (list 1491f9150 shared with _SNAP_OBJECT_JOINT_TO_RATIO); scripts pass _GET_STATE_OF_OBJECT_JOINT values."
}
```
