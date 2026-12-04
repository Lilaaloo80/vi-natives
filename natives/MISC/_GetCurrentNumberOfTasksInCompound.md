---
ns: MISC
aliases: ["_GET_CURRENT_NUMBER_OF_TERRITORY_ACTIVITIES"]
confidence: rage.tools iter2-medium
---
## _GET_CURRENT_NUMBER_OF_TASKS_IN_COMPOUND

```c
// 0x3AD0964A4EA29E71
int _GET_CURRENT_NUMBER_OF_TASKS_IN_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C09340",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "compound record dword +0x84, the entry count of its task set that _ADD_TURF_TASK increments on insert; 0 when missing; shared.cs adds it to _GET_COMPOUND_NUM_COMPLETED_TASKS to score compounds. Sorts in the GetCurrentNumberOf run."
}
```
