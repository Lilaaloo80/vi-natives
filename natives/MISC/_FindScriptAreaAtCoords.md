---
ns: MISC
aliases: ["_GET_SCRIPT_AREA_AT_COORDS"]
confidence: rage.tools iter1-high
---
## _FIND_SCRIPT_AREA_AT_COORDS

```c
// 0xD502D51366AA74F3
Hash _FIND_SCRIPT_AREA_AT_COORDS(Vector3 coords);
```

## Parameters
* **coords**:

## Return value

## Research
```json
{
 "rva": "0x03E84240",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03E84240->0x1420a1960 runs spatial query (type 0x6d,mask 0x400) returning script area id (+0x14) or 0; shared.cs:154067/154128 feed result to _PICK_RANDOM_SCRIPT_AREA_ENTRY; sits between FILL_* and FIRE_SINGLE_BULLET (C++ FireSingleBullet*), proving FIND_ verb"
}
```
