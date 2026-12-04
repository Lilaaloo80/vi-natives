---
ns: PED
confidence: rage.tools estimate low
---
## _IS_INCAPACITATED

```c
// 0x8DB981B67C2A6B29
BOOL _IS_INCAPACITATED(Ped p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BCF870",
 "calls": 72,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: task tree +0x350 runs task 0x13f, and not 0x12c, nor 0x132 when p1, nor 0x12f when p2. Scripts OR it with IS_PED_RAGDOLL/_IS_PED_LYING_DOWN and test it beside _IN_DOWNED_MOTION_STATE. Sorts _IS_FRIENDLY_WITH_PED < x < IS_INSTANTLY_*."
}
```
