---
ns: LAW
aliases: ["_IS_POINT_IN_ANY_ZONE_OF_TYPE", "_IS_POINT_IN_ANY_CRIME_AREA_OF_TYPE"]
confidence: rage.tools iter2-medium
---
## _IS_POINT_IN_ANY_CRIME_AREA_OF_FACTION_TYPE

```c
// 0xB1753F84B3925BEB
BOOL _IS_POINT_IN_ANY_CRIME_AREA_OF_FACTION_TYPE(Vector3 p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C1B160",
 "calls": 25,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Coords twin of 0xDF23: 145475f90 walks every law record map in pool 0x1499ab288 and tests the point with 140b1ff50 for the faction type; scripts pass script area positions with type 0 beside IS_LAW_INCIDENT_ACTIVE."
}
```
