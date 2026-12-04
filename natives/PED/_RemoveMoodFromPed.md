---
ns: PED
aliases: ["_REMOVE_MODIFIER_FROM_PED"]
confidence: rage.tools iter1-high
---
## _REMOVE_MOOD_FROM_PED

```c
// 0x8D7996B61B2A921B
void _REMOVE_MOOD_FROM_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD3FC0",
 "calls": 308,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BD3FC0->FUN_144be5a20 pops moodHash from comp 0x25 stack +0x1638 (FUN_1436001f0) and clears via FUN_1436001a0; inverse of _PUSH_PED_MOOD (0x04BD3A00). 308 calls pass Hash('relaxed'/'excited'/'drunk'). Fits REMOVE_GROUP..REMOVE_NAVMESH_BLOCKING_OBJECT."
}
```
