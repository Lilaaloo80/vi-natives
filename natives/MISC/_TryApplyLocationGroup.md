---
ns: MISC
aliases: ["_TRY_GET_LOCATION_STATE", "_TRY_APPLY_LOCATION_STATES"]
confidence: rage.tools estimate low
---
## _TRY_APPLY_LOCATION_GROUP

```c
// 0xAF373E716D510F6C
BOOL _TRY_APPLY_LOCATION_GROUP(Hash p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD97B0",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: inserts key (0xED9B520C) into map 0x149e250b0 with the array; each element is looked up as a location in 0x149e25070 and refreshed. Key is the group _CLEAR_ENABLED_LOCATION_GROUP erases; STATES noun unsupported. Sorts _TRIGGER_<x<_TRY_GET_."
}
```
