---
ns: MISC
aliases: ["_GET_WIN_COUNT_OF_TERRITORY"]
confidence: rage.tools iter2-medium
---
## _GET_VISIT_COUNT_OF_COMPOUND

```c
// 0x1D8CEC47A52B0F48
int _GET_VISIT_COUNT_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0CC90",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Reads int +0x34 of the compound record (lookup 142ace480); _SET_VISIT_COUNT_OF_COMPOUND writes the same field and scripts write getter+1 once per activation, also using it as a Random seed and n%3 variation. Sorts _GET_VALUE_OF_PHOTO_SETTING<x<GET_WORLD_POS.."
}
```
