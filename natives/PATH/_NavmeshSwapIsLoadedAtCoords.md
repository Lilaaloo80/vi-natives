---
ns: PATH
aliases: ["_NAVMESH_IS_SWAP_LOADED_AT_COORDS"]
confidence: rage.tools exe-ghidra-medium
---
## _NAVMESH_SWAP_IS_LOADED_AT_COORDS

```c
// 0xD43C85B2C1B32EA3
BOOL _NAVMESH_SWAP_IS_LOADED_AT_COORDS(Any swapId, Vector3 coords);
```

## Parameters
* **swapId**:
* **coords**:

## Return value

## Research
```json
{
 "rva": "0x04BD2AD0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Checks the swap id with the helper of _NAVMESH_IS_SWAP_ACTIVE, maps coords to a navmesh cell (FUN_145104670/FUN_144f0eb80) and searches that cell's swap list for the id. Script calls it after ARE_ALL_NAVMESH_REGIONS_LOADED with a fixed point."
}
```
