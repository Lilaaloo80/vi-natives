---
ns: PED
aliases: ["_REGISTER_ENTITY_WITH_PED"]
confidence: rage.tools estimate low
---
## _RECOGNISE_ENTITY_FOR_PED

```c
// 0x5EBF4ADCC6B66A5A
void _RECOGNISE_ENTITY_FOR_PED(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD3B60",
 "calls": 652,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: adds the entity once to the ped component's capped list +0x194/+0x198 that _UNREGISTER_ENTITY_WITH_PED removes from, target object shared with TASK_LOOK_AT_ENTITY. REGISTER cannot sort before official REFRESH_CARRIED_PED_FOR_PED."
}
```
