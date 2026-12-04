---
ns: PATH
aliases: ["_EVALUATE_ROUTE_TO_COORD", "_ENABLE_JUNCTION_ENTRANCE_PRIORITY"]
confidence: rage.tools iter2-medium
---
## _ENABLE_JUNCTION_ENTRANCE_STOP

```c
// 0x257073C642C90323
BOOL _ENABLE_JUNCTION_ENTRANCE_STOP(int p0, Vector3 p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0445D500",
 "calls": 16,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Same as C8F7 but +0xc31=0: light update skips the entrance's phase, so that entrance stays red; clubscuffle uses it with coords else 921B (all red); convoy robbery stops a junction entrance 10000 ms; sorts after _ENABLE_GAMEMODE"
}
```
