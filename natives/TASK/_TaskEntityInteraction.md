---
ns: TASK
aliases: ["_TASK_EQUIP_ITEM"]
confidence: rage.tools iter1-high
---
## _TASK_ENTITY_INTERACTION

```c
// 0xCEEFB77101293046
BOOL _TASK_ENTITY_INTERACTION(Ped p0, Any* params);
```

## Parameters
* **p0**:
* **params**:

## Return value

## Research
```json
{
 "rva": "0x044C4D60",
 "calls": 203,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044C4D60->0x044e9860: builds interaction task via FUN_1444d5d90/FUN_1444d60b0 and dispatches ScriptTaskTypes[0x31]=0xCC6446AB=joaat(\"SCRIPT_TASK_ENTITY_INTERACTION\"); 203 calls targeting doors/peds; fits TASK_ENTER_ANIM_SCENE..TASK_EVERYONE_LEAVE_VEHICLE."
}
```
