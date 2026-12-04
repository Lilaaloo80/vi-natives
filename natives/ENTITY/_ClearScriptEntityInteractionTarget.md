---
ns: ENTITY
aliases: ["_CLEAR_INTERACTION_ENTITY_STATE", "_CLEAR_SCRIPTED_INTERACTION_STATE"]
confidence: rage.tools iter2-medium
---
## _CLEAR_SCRIPT_ENTITY_INTERACTION_TARGET

```c
// 0x8AFBFE47C719B4D7
void _CLEAR_SCRIPT_ENTITY_INTERACTION_TARGET(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C065F0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "+0x1e0 interaction record qword +0xa90 = 2: zeroes count +0xa94 of the 0x40-byte target list _SET_SCRIPT_ENTITY_INTERACTION_TARGET (0x8D89) appends to; shared.cs calls both on the same f_28.Method_15() entity, clear before re-adding."
}
```
