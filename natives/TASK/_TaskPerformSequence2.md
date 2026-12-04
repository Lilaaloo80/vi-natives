---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_PERFORM_SEQUENCE_2

```c
// 0x6291CF62B03F5079
void _TASK_PERFORM_SEQUENCE_2(Ped p0, int p1, float p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044C7730",
 "calls": 91,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x044C7730->0x044e1290: ScriptTaskTypes[0x8d] SCRIPT_TASK_PERFORM_SEQUENCE via SharedBy3_TaskPerformSequence with 2 delay floats forwarded to FUN_141a5f680; exact RDR3 _TASK_PERFORM_SEQUENCE_2 match in TASK_PAUSE..TASK_PERFORM_SEQUENCE_FROM_PROGRESS."
}
```
