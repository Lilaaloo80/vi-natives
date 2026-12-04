---
ns: PED
aliases: ["_GET_CAN_PED_NAVIGATE_TO_COORD"]
confidence: rage.tools estimate low
---
## _GET_BEST_ROUTE_TO_COORD_EXISTS

```c
// 0x96F1441FCF093B9A
BOOL _GET_BEST_ROUTE_TO_COORD_EXISTS(Ped p0, Vector3 p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A82230",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: resolves the ped, reads optional fishing-task state (+0x594) and calls a query with the coords and float, returning a byte; story000 stores it once before choosing a navigation path. Noun guessed; window GET_BEST_PED_WEAPON..GET_BLOCKING_*."
}
```
