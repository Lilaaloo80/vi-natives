---
ns: TASK
aliases: ["TASK_GOTO_ENTITY_OFFSET_XYZ_AIMING", "_TASK_GOTO_ENTITY_OFFSET_XYZ_AIMING"]
confidence: rage.tools hash-proven
---
## TASK_GOTO_ENTITY_OFFSET_XY_AIMING

```c
// 0x7BBFF09D6FE42966
void TASK_GOTO_ENTITY_OFFSET_XY_AIMING(Entity p0, Entity target, BOOL p2, int duration, float radius, float xOffset, float yOffset, float zOffset, int flags);
```

## Parameters
* **p0**:
* **target**:
* **p2**:
* **duration**:
* **radius**:
* **xOffset**:
* **yOffset**:
* **zOffset**:
* **flags**:

## Research
```json
{
 "rva": "0x044C6500",
 "calls": 1,
 "arg_cells": 11,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x901BD69984400F62 (TASK_GOTO_ENTITY_OFFSET_XY_AIMING)"
}
```
