---
ns: PED
aliases: ["_SET_PED_IS_PRIORITY_TARGET"]
confidence: rage.tools estimate low
---
## _SET_PED_IS_INTERRUPTIBLE

```c
// 0xF06F288995004337
void _SET_PED_IS_INTERRUPTIBLE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD93E0",
 "calls": 86,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: via comp 0x40's owner, writes the bool to +0x2b8 and +0x2f2 of comp 0xb (event/awareness comp of _ARE_PED_AWARE_OF_ENTITY); set 1 on guards/combat peds, 0 when no longer active. Noun guessed; window IS_IGNORED..JOB_STATE."
}
```
