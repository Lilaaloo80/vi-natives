---
ns: PED
aliases: ["_DELETE_AI_GROUP"]
confidence: rage.tools iter2-medium
---
## _DO_AI_GROUP_CLEANUP

```c
// 0xEB9443B72FDDEC28
void _DO_AI_GROUP_CLEANUP(Any* p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF3530",
 "calls": 1503,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(&group,bool) removes every member of the 0x9E92 AI group (same release path as 0xBB80), marks it dead (+0x1D8) and zeroes the handle; scripts call it with 1 in cleanup; window DISTANT_COP_CAR_SIRENS..DOES_CONTEXT forces a Do-prefix"
}
```
