---
ns: VEHICLE
aliases: ["_GET_POSSIBLE_LINKED_ITEMS_FOR_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _GET_POSSIBLE_PRESETS_FOR_VEHICLE

```c
// 0xC16C62D9131B10A7
void _GET_POSSIBLE_PRESETS_FOR_VEHICLE(Vehicle p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A85620",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Vehicle's current item (comp +0x2e0) in item table 14a922f20, copies item list +0x2c/+0x30 hashes into a script array (list 0x5E72 reads by item); boatdisaster applies a matching entry with _APPLY_VEHICLE_PRESET_BY_HASH."
}
```
