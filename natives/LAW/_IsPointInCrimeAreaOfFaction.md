---
ns: LAW
confidence: rage.tools iter2-medium
---
## _IS_POINT_IN_CRIME_AREA_OF_FACTION

```c
// 0x81FC72D73621E286
BOOL _IS_POINT_IN_CRIME_AREA_OF_FACTION(Vector3 p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C1B1C0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Coords twin of 0x5AF5: 142af63c0 walks pool 0x1499ab288 law record maps, 142af09a0 for the faction then its child factions; scripts pass GET_ENTITY_COORDS(PLAYER) and Hash(\"law\")."
}
```
