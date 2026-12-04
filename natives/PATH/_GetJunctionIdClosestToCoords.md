---
ns: PATH
aliases: ["_GET_NEAREST_ROUTE_TO_COORDS"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_JUNCTION_ID_CLOSEST_TO_COORDS

```c
// 0x59B3347D71B7FBF2
BOOL _GET_JUNCTION_ID_CLOSEST_TO_COORDS(Vector3 coords, Any* junction);
```

## Parameters
* **coords**:
* **junction**:

## Return value

## Research
```json
{
 "rva": "0x0445E220",
 "calls": 94,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(vec, &id) -> bool: 144ed8850 scans the 128 junction records (0xc70 stride) for the nearest active one within range and writes its id (+0xbe0); scripts feed the id to 9504/_JUNCTION_GET_ENTRANCE_INFO/C8F7/2570"
}
```
