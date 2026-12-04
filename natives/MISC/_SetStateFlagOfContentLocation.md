---
ns: MISC
aliases: ["_SET_STATE_OF_CONTENT_LOCATION", "_SET_POI_FLAG"]
confidence: rage.tools iter1-medium
---
## _SET_STATE_FLAG_OF_CONTENT_LOCATION

```c
// 0xF7049FB4CE6EA969
void _SET_STATE_FLAG_OF_CONTENT_LOCATION(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8A00",
 "calls": 267,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03CD8A00->0x143cdc790 switches on flag index to set bit in +0x10 of content-location table 0x149e25070 and notify listeners; exact setter twin of MISC::_IS_STATE_FLAG_OF_CONTENT_LOCATION_SET (0x03CD4AC0) and clear twin 0xC663AE0D5D968A80. Fits SET_PED_WALLA..SET_VEHICLE_POP."
}
```
