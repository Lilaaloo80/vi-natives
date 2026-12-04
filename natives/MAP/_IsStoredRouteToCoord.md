---
ns: MAP
confidence: rage.tools estimate low
---
## _IS_STORED_ROUTE_TO_COORD

```c
// 0x78E472443269B83F
BOOL _IS_STORED_ROUTE_TO_COORD(int p0, Vector3 p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04503A50",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: coord twin of 0x8F65: builds a target from the coords and tests the same lists (+0x20/+0x330 mode 0, +0x350/+0x660 mode 1). gamemodes calls (0, coord, 1, 0) and pushes the result to a UI field. Sorts after the blip form."
}
```
