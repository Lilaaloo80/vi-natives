---
ns: PED
aliases: ["_GET_TRAFFIC_REACTION_FLAG"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_SPORTS_PED_FLAG

```c
// 0xBC06F313686F26B2
BOOL _GET_SPORTS_PED_FLAG(Ped p0, int flag);
```

## Parameters
* **p0**:
* **flag**:

## Return value

## Research
```json
{
 "rva": "0x04A85E20",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "CPed component (same as _GET_SPORTS_PED_DATA/_SET_SPORTS_PED_FLAG) +0x5c bit test by index; scripts compare result then call _SET_SPORTS_PED_FLAG(ped, 3, v) with the same index: getter of that setter."
}
```
