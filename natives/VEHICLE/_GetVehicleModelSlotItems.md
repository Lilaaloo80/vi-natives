---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _GET_VEHICLE_MODEL_SLOT_ITEMS

```c
// 0xC08ADF8833F50C7F
BOOL _GET_VEHICLE_MODEL_SLOT_ITEMS(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A86D50",
 "calls": 46,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: table 14a922f48 by first key, record list searched by second key (one call passes _GET_CURRENT_VEHICLE_ITEM), its ints copied into the array, true when non-empty. Window NumberOfSeats<x<ModelValue (span 1)."
}
```
