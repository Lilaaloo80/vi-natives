---
ns: TASK
aliases: ["_TASK_USE_AMBIENT_BEHAVIOUR"]
confidence: rage.tools iter1-high
---
## _TASK_UNALERTED

```c
// 0x5A6D974A56FD1096
void _TASK_UNALERTED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C8940",
 "calls": 26,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x044C8940->0x044dd300: ScriptTaskTypes[0x04] (0x9C6B7A64=SCRIPT_TASK_UNALERTED, adjacent to 0x05=SCRIPT_TASK_ALERTED); constructs unalerted ambient task via SharedBy6_TaskWanderInArea; sits right after TASK_ANIMAL_UNALERTED (C++ TaskUnalertedAnimal)."
}
```
