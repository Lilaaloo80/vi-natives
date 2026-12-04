---
ns: TASK
aliases: ["_TASK_DEFEND_AGAINST_PED", "_TASK_DOG_CONFRONT_PED"]
confidence: rage.tools iter1-high
---
## _TASK_DOG_CONFRONT

```c
// 0x204C99396C7344D9
void _TASK_DOG_CONFRONT(Entity p0, Ped target, BOOL p2, float p3, float p4, float p5);
```

## Parameters
* **p0**:
* **target**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x044C4AF0",
 "calls": 11,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "0x044C4AF0->0x044ea700: builds task 0x17A and dispatches ScriptTaskTypes[0x20]=0x9F8498A0=joaat(\"SCRIPT_TASK_DOG_CONFRONT\"); scripts call on dogs after Hash(\"ctaskdogconfront\"); fits TASK_COWER..TASK_DUCK."
}
```
