---
ns: TASK
aliases: ["TASK_STAY_IN_COVER"]
confidence: rage.tools estimate low
---
## _CLEAR_PED_MOVE_TARGET

```c
// 0xA3AE83F2BD1CAD11
void _CLEAR_PED_MOVE_TARGET(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD400",
 "calls": 57,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: demoted TASK_STAY_IN_COVER. Ped comp 0x2e gets a default descriptor (vtable 1466e16e8, 40000.0) that _UPDATE_PED_TASK_TARGET_ENTITY fills with a target; no cover task built. Scripts call it when no target. Clear block ClearPedD<x<ClearPedR."
}
```
