---
ns: MOBILE
aliases: ["_CAN_PED_EXIT_ITEM_INTERACTION"]
confidence: rage.tools iter2-medium
---
## _CAN_PED_START_CELL_CAM

```c
// 0x954E99E9B5AD21EC
BOOL _CAN_PED_START_CELL_CAM(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C12600",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Ped -> item-interaction task 0x162 byte +0xa88, the same flag 0x9D11 requires ==1 before starting the cam task; gamemodes ANDs it with 0x6B35 then calls 0x9D11 and reads GET_CELL_CAM_LENS_INDEX. Sorts CanPedEnterMobilePhoneState..CanPedUseMobilePhone."
}
```
