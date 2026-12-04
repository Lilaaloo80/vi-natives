---
ns: TASK
aliases: ["_TASK_HAIL_VEHICLE", "_TASK_HAND_GESTURE_AT_TARGET"]
confidence: rage.tools iter1-medium
---
## _TASK_HANDOVER

```c
// 0x7446FD70077FF260
BOOL _TASK_HANDOVER(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C69C0",
 "calls": 37,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044C69C0->0x044e4a40: forces interaction type 2 & default hash 0xAAF21138 via FUN_1444d5d90/d60b0 (ScriptTaskTypes[0x31] SCRIPT_TASK_ENTITY_INTERACTION); bankrobberygetawayamateurcrew/vehicletip/targetpracticerednecks use for cash/item handovers; sorts < HANDS_UP."
}
```
