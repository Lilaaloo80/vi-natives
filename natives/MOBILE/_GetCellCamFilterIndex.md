---
ns: MOBILE
confidence: rage.tools exe-ghidra-medium
---
## _GET_CELL_CAM_FILTER_INDEX

```c
// 0x19A0C5033BDC7EBE
int _GET_CELL_CAM_FILTER_INDEX(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13170",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "ped -> cell-cam task 0x1cd (140a6c470) int +0x274; gamemodes reads it with 0x82ED (count of the same list) and shows index+1 of count as localized text."
}
```
