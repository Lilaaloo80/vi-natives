---
ns: MISC
aliases: ["_GET_OWNED_ESTATES_INFO_FOR_CHARACTER"]
confidence: rage.tools estimate low
---
## _GET_OWNED_ESTATE_LOTS_FOR_CHARACTER

```c
// 0x8CAFBB99DFF17B5F
Any _GET_OWNED_ESTATE_LOTS_FOR_CHARACTER(int p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0445E5D0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: same args and filler 1415b2b10 as AEC2 but returns 8-cell (0x40) records, the lot stride: story000 skips f_2C&2 (lot flag +0x2C) and f_0=='valet_parking'. Sorts after _GET_OWNED_ESTATE_HASHES_FOR_CHARACTER"
}
```
