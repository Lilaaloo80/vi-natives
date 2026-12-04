---
ns: MAP
aliases: ["_IS_LOCATION_IN_AREA_OF_TYPE"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_LOCATION_REVEALED_IN_FOW_AREA

```c
// 0x7F9AA9034D23A7FB
BOOL _IS_LOCATION_REVEALED_IN_FOW_AREA(Vector3 coords, Hash area);
```

## Parameters
* **coords**:
* **area**:

## Return value

## Research
```json
{
 "rva": "0x044C00C0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "FUN_141713380: minimap FOW manager (shared with RESET_MINIMAP_FOW/SET_MINIMAP_FOW_REVEAL_*), coords turned into a cell key (vfunc +0x40), area hash looked up in buckets +0x120/+0x128, then the cell in its revealed set; scripts pass area 0x36548962"
}
```
