---
ns: PED
aliases: ["_CLEAR_HAND_TO_HAND_COMBAT_TASK"]
confidence: rage.tools estimate low
---
## _CLEAR_HAND_TO_HAND_TASK_FLAG

```c
// 0x6652173C0D388D13
void _CLEAR_HAND_TO_HAND_TASK_FLAG(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC7AF0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if the ped's task list holds melee task 0x89, finds it (finder shared with _SET/_CLEAR_PED_MELEE_ACTION) and clears bit 1 of byte +0x133; missingtouristsconclusion calls it on the player before _CLEAR_SPECIFIC_PED_TASK. Flag unread."
}
```
