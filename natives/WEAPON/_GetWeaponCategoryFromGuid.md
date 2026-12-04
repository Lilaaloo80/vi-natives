---
ns: WEAPON
confidence: rage.tools estimate low
---
## _GET_WEAPON_CATEGORY_FROM_GUID

```c
// 0x9A7476CB0B95515E
int _GET_WEAPON_CATEGORY_FROM_GUID(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A87A70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: inventory id + guid -> item weapon info, returns 1, 2 or 4 by which 144aa9d50 category bit matches (the bits 0x053D tests), else 0; arcadegamesurvivor compares ==4. Window GET_WAYPOINT_DISTANCE_ALONG_ROUTE..GET_WEAPON_OBJECT_FROM_PED."
}
```
