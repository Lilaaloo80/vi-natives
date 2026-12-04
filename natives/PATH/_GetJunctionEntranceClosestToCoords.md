---
ns: PATH
aliases: ["_GET_INDEX_OF_NEAREST_ROUTE_NODE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_JUNCTION_ENTRANCE_CLOSEST_TO_COORDS

```c
// 0x9504A68AF6E55DAB
int _GET_JUNCTION_ENTRANCE_CLOSEST_TO_COORDS(int junction, Vector3 coords);
```

## Parameters
* **junction**:
* **coords**:

## Return value

## Research
```json
{
 "rva": "0x0445E1C0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(junction id, vec) -> int: resolves the junction with the resolver _JUNCTION_GET_ENTRANCE_INFO uses, 1435f1cb0 returns the entrance nearest the coords (<30m) or -1; nieemergent passes the result to _JUNCTION_GET_ENTRANCE_INFO"
}
```
