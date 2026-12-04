---
ns: TASK
aliases: ["TASK_HOGTIEABLE"]
confidence: rage.tools estimate low
---
## _TASK_PLAY_JUMP_VARIANT

```c
// 0xD55E176AFBCE32A7
void _TASK_PLAY_JUMP_VARIANT(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C7BB0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: demoted TASK_HOGTIEABLE. Builds jump task 0x1B7 in mode 3 (TASK_JUMP uses 0, TASK_CLIMB 1) at priority 0x103; script calls it on a deer after ragdoll. Sorts TaskPlayEvasiveAnim<x<TaskPutPedDirectlyIntoCover; Hogtieable broke it."
}
```
