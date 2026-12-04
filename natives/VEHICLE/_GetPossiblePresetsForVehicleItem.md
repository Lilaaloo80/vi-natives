---
ns: VEHICLE
aliases: ["_GET_POSSIBLE_LINKED_ITEMS_FOR_VEHICLE_ITEM"]
confidence: rage.tools r1-medium
---
## _GET_POSSIBLE_PRESETS_FOR_VEHICLE_ITEM

```c
// 0x5E7295BC62A9C0D7
void _GET_POSSIBLE_PRESETS_FOR_VEHICLE_ITEM(Hash p0, Any* p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A855D0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Item table 14a922f20 by hash: copies the item's +0x2c/+0x30 list (tag-filtered) into the array; the same list 0xC16C _GET_POSSIBLE_PRESETS_FOR_VEHICLE returns, whose entries go to _APPLY_VEHICLE_PRESET_BY_HASH. Shared noun; ..._ITEM sorts before ..._VEHICLE."
}
```
