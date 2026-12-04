---
ns: LAW
aliases: ["_IS_TARGET_PERCEIVED_BY_PED"]
confidence: rage.tools estimate low
---
## _IS_TRESPASSING_IN_AREA

```c
// 0x36BEC24606253710
BOOL _IS_TRESPASSING_IN_AREA(Ped p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BD2490",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: same law comp, kind mask and level rule as _IS_TRESPASSING_IN_ANY_AREA but looks up one area record by id in the +0x1e0 hash map, plus volume entries +0x1f0 tested by containment; true when level 0. Script loops ids with player, mask 7."
}
```
