---
ns: MISC
aliases: ["_ARE_ALL_COMPOUND_ACTIVITIES_REWARDED"]
confidence: rage.tools iter2-medium
---
## _ARE_ALL_TASKS_OF_COMPOUND_CONFIRMED

```c
// 0xD80E589A54AFD484
BOOL _ARE_ALL_TASKS_OF_COMPOUND_CONFIRMED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C05980",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "same count test as 0xB55A but per-task check 142afbe40 compares counter +2 with target +0x10, the test _IS_TASK_OF_COMPOUND_CONFIRMED uses; scripts advance stage 1->2 on it after 0xB55A. Sorts after ...COMPLETE."
}
```
