---
ns: TASK
confidence: rage.tools estimate low
---
## _IS_PED_RUNNING_ITEM_USE_TASK

```c
// 0xB5664A396CABC709
BOOL _IS_PED_RUNNING_ITEM_USE_TASK(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C0860",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: task 0x1C3 in tree +0x650 (or +0x658 when the bool is set), else item-interaction task with mode +0x770 == 0xB passing 1412a8910; story treats true as done. Task noun a guess. _IS_PED_RIDING_ON_VEHICLE < x < IS_PED_RUNNING_TASK_ITEM_INTERACTION"
}
```
