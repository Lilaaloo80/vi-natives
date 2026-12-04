---
ns: VEHICLE
aliases: ["_GET_COMPONENT_INDEX_BY_NAME", "_GET_CURRENT_EQUIPMENT_ID_FOR_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _GET_CURRENT_MOD_ITEM_IN_SLOT_ON_VEHICLE

```c
// 0x5F92584040AFFA8B
int _GET_CURRENT_MOD_ITEM_IN_SLOT_ON_VEHICLE(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A82780",
 "calls": 176,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Walks the vehicle's fitted list (+0x304/+0x308) for the entry whose slot hash matches and returns its item (+0x20); slots tracker/cargo/livery/alarm/dirt; result fed to _REMOVE_MOD_ITEM_FROM_VEHICLE. Sibling of _GET_MOD_ITEMS_IN_SLOT_ON_VEHICLE."
}
```
