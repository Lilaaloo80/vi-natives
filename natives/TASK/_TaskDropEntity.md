---
ns: TASK
aliases: ["_TASK_DROP_CARRIED_ENTITY"]
confidence: rage.tools iter1-high
---
## _TASK_DROP_ENTITY

```c
// 0x3DDECB7038C26DBE
void _TASK_DROP_ENTITY(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C4BD0",
 "calls": 320,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044C4BD0->0x044e9c40: builds drop-carried task from struct (flags, entity/list, target/coord) and dispatches ScriptTaskTypes[0x28]=0x7AA30F10=joaat(\"SCRIPT_TASK_DROP_ENTITY\"); 320 calls with _GET_FIRST_ENTITY_PED_IS_CARRYING; fits TASK_COWER..TASK_DUCK."
}
```
