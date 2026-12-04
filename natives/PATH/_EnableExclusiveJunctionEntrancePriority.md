---
ns: PATH
aliases: ["_ENSURE_ROUTE_TO_COORD"]
confidence: rage.tools iter2-medium
---
## _ENABLE_EXCLUSIVE_JUNCTION_ENTRANCE_PRIORITY

```c
// 0xC8F712EF944356CC
BOOL _ENABLE_EXCLUSIVE_JUNCTION_ENTRANCE_PRIORITY(int p0, Vector3 p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0445D440",
 "calls": 56,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Entrance nearest coords (<30m): +0xc30=1,+0xc31=1 exclusive, +0xc34 its phase mask, +0xc38 ms, +0xc3c now; light update then holds that entrance's phase (green); scripts call it after 921B with 20000; twin of 2570"
}
```
