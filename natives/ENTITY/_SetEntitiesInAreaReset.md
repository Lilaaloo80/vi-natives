---
ns: ENTITY
aliases: ["_SET_SCRIPT_AREA_ENTITIES_RESET"]
confidence: rage.tools estimate low
---
## _SET_ENTITIES_IN_AREA_RESET

```c
// 0xB07552FE99D2DBBD
void _SET_ENTITIES_IN_AREA_RESET(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BCF60",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: script area by id (144f1f810); walks the global entity list, tests positions with area shape vf+0x40 and zeroes int +0x15c of each hit's carriable/interaction component 0x21; cashierquits calls it before CLEAR_PED_TASKS"
}
```
