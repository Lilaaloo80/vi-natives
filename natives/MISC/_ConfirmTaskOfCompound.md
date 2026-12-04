---
ns: MISC
aliases: ["_CONFIRM_COMPOUND_ITEM"]
confidence: rage.tools iter2-high
---
## _CONFIRM_TASK_OF_COMPOUND

```c
// 0x468C4356AD8674E6
void _CONFIRM_TASK_OF_COMPOUND(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C06830",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Copies the task entry's progress ushort[0] into ushort[1], the field _IS_TASK_OF_COMPOUND_CONFIRMED compares with the target +0x10, and posts event 4 once reached; scripts call it right after _SET_TASK_OF_COMPOUND_COMPLETED(c,t,1)."
}
```
