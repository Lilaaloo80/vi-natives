---
ns: INVENTORY
confidence: rage.tools iter1-medium
---
## _REMOVE_INVENTORY_ITEMS_BY_GUID

```c
// 0x462AB879AFF3BBB1
int _REMOVE_INVENTORY_ITEMS_BY_GUID(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8C000",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A8C000->0x04aa5f50: looks up inventory 0x14a922bd8 and 16-byte guid item, invokes 0x142ee5710 (backend transfer+0x141794d60 remove, reason 0x1fd3f26b), returns op id; shared.cs matches 0xD751/0x3785 siblings. Window MODIFY_VEHICLE_TOP_SPEED..REQUEST_WEAPON_HIGH_DETAIL_MODEL."
}
```
