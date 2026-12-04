---
ns: MOBILE
confidence: rage.tools exe-ghidra-medium
---
## _GET_CELL_CAM_NUM_LENSES

```c
// 0xED5232186B69FB6C
int _GET_CELL_CAM_NUM_LENSES(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13290",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "ped -> cell-cam task 0x1cd: int +0x25c when list +0x248 exists, else 0; always read right after 0x94DE's index."
}
```
