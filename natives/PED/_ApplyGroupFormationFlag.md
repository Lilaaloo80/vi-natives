---
ns: PED
confidence: rage.tools estimate low
---
## _APPLY_GROUP_FORMATION_FLAG

```c
// 0x7CF9727F0F8AE43A
BOOL _APPLY_GROUP_FORMATION_FLAG(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BC68A0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: resolves the ped group (REMOVE_GROUP resolver); if formation +0x1250 passes vfunc +0xE0, stores the bool at group +0x12DF and returns TRUE, else FALSE; one call just before DOES_GROUP_EXIST; window AddScenarioBlockingArea..ApplyPedBlood"
}
```
