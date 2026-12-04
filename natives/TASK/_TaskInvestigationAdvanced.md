---
ns: TASK
aliases: ["_TASK_ITEM_INTERACTION_WITH_ENTITY"]
confidence: rage.tools iter1-medium
---
## _TASK_INVESTIGATION_ADVANCED

```c
// 0x1787362C8E3DD9D5
void _TASK_INVESTIGATION_ADVANCED(Entity p0, Vector3* params);
```

## Parameters
* **p0**:
* **params**:

## Research
```json
{
 "rva": "0x044C6E00",
 "calls": 60,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044C6E00->0x044e3710: ScriptTaskTypes[0x6c] (0x7AF5ED79=SCRIPT_TASK_INVESTIGATE) sharing SharedBy2_TaskInvestigate with TASK_INVESTIGATE; takes Ped + 80B struct (target entity/coords, instigator ped, flags, hashes); sorts TASK_INVESTIGATE..TASK_JUMP."
}
```
