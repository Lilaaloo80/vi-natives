---
ns: MOBILE
aliases: ["_CELL_CAM_DEACTIVATE_FOR_PED", "_CLEAR_CELL_CAM_FILTER_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _CLEAR_MOBILE_PHONE_FILTER_FOR_PED

```c
// 0x9969DAA0EF7B46F3
void _CLEAR_MOBILE_PHONE_FILTER_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C12780",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(ped): writes 0 into the ped blackboard under key 1476139b8, the key 0x7657 writes with a record of the filter table 1476139c0 (_GET_MOBILE_PHONE_FILTER_COUNT); gamemodes calls it when the selected filter entry is 0, else 0x7657."
}
```
