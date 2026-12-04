---
ns: VEHICLE
aliases: ["_GET_MOD_SLOT_ITEMS"]
confidence: rage.tools iter2-medium
---
## _GET_MOD_SLOTS_FOR_VEHICLE

```c
// 0x2E5604C482904422
void _GET_MOD_SLOTS_FOR_VEHICLE(Vehicle p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A845C0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Vehicle model -> vehicle item table 0x14a922f20 record, collects the unique ints of its sub-lists into a script array; shared.cs iterates them as slot keys for _GET_CURRENT_EQUIPMENT_ID_FOR_VEHICLE. Sorts _GET_MOD_KIT_ITEMS < x < _GET_MODEL_ITEM_KEYS."
}
```
