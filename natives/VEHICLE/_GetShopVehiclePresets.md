---
ns: VEHICLE
aliases: ["GET_TOW_HOOK_POSITION", "_GET_SLOT_HASHES_FOR_VEHICLE"]
confidence: rage.tools estimate low
---
## _GET_SHOP_VEHICLE_PRESETS

```c
// 0xF8E8A410C61F68B1
void _GET_SHOP_VEHICLE_PRESETS(Vehicle p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A85D60",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: handler calls the very same body as 0xC16C (folded): vehicle item +0x2c/+0x30 hashes into a script array; a shared vehicle class tests membership next to _GET_MOD_ITEMS_IN_SLOT_ON_VEHICLE. Window GetShopTypesForVehicleItem..GetSportsPedData."
}
```
