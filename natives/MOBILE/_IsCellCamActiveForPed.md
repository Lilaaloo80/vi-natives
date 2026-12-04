---
ns: MOBILE
confidence: rage.tools iter2-medium
---
## _IS_CELL_CAM_ACTIVE_FOR_PED

```c
// 0xE2EB7E2EB1B8BA6C
BOOL _IS_CELL_CAM_ACTIVE_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C14130",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Ped -> task tree +0x650 lookup of task 0x1cd != 0; gamemodes calls _EXIT_CELL_CAM_FOR_PED on PLAYER_PED_ID when true. Window InitObjectPhysics..IsCommerceDataFetchInProgress holds."
}
```
