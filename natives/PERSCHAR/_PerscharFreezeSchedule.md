---
ns: PERSCHAR
confidence: rage.tools iter2-medium
---
## _PERSCHAR_FREEZE_SCHEDULE

```c
// 0xFDDFBFA4BF97F79E
void _PERSCHAR_FREEZE_SCHEDULE(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD33C0",
 "calls": 44,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Perschar record +0x28 (whose +0x48 is the schedule _GET_PERSCHAR_SCHEDULE reads): if a schedule is set, +0x41 = 1 and +0x44 = +0x10 snapshot; 0x2C60 clears +0x41. Scripts pass _QUERY_PERSCHAR_INDEX_FROM_HASH. Sorts before its UNFREEZE twin."
}
```
