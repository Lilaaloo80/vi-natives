---
ns: OBJECT
aliases: ["_GET_MOVABLE_JOINT_STATE"]
confidence: rage.tools estimate low
---
## _GET_LOCKABLE_JOINT_STATE

```c
// 0x1E2C169EA3892D5A
int _GET_LOCKABLE_JOINT_STATE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FFF70",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: checks the object joint as _LATCH_OBJECT_JOINT does (SharedBy38), then returns the fragment part byte +0x8C, or 0xFF. Script walks joints 0..7 with _HAS_ENTITY_OBJECT_JOINT and picks the first that returns 0. After _GET_LOCKABLE_JOINT_MAX_STRENGTH."
}
```
