---
ns: VEHICLE
aliases: ["_BAKE_VEHICLE_SETUP_HASH"]
confidence: rage.tools iter2-medium
---
## _BAKE_VEHICLE_SETUP_FROM_DATA

```c
// 0x07F708582FFBA237
Hash _BAKE_VEHICLE_SETUP_FROM_DATA(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A7F120",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "item 0: stored-state record (list 14a4b9c30) by id; else vehicle item table 14a922f20 + mod array; builds a setup in pool 14a4a03c8 that _EQUIP_VEHICLE_SETUP_FORCED applies and releases. Verb BAKE inferred; window A..Bl."
}
```
