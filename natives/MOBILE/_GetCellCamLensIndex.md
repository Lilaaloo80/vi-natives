---
ns: MOBILE
confidence: rage.tools exe-ghidra-medium
---
## _GET_CELL_CAM_LENS_INDEX

```c
// 0x94DEE5E8B9DAF941
int _GET_CELL_CAM_LENS_INDEX(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C131D0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "ped -> cell-cam task 0x1cd int +0x270; read with 0xED52 (count of the same list) after 0x954E/0x6B35 checks; second index list of the camera task, noun a guess."
}
```
