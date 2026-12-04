---
ns: VEHICLE
confidence: rage.tools iter1-medium
---
## _GET_VEHICLE_MOD_FLAG

```c
// 0x49332DB0E89E355E
BOOL _GET_VEHICLE_MOD_FLAG(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A86BE0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A86BE0->0x04aaae20: vehicle mod comp 0x1e (0x144e68150), maps hash via 0x1493f35b8 to index <0x420 and tests bit in comp+0x3d0 bitset. shared.cs tests mod/slot hashes incl. 0xE6C55472. Window GET_VEHICLE_LAYOUT_HASH..GET_VEHICLE_MODEL_NUMBER_OF_SEATS."
}
```
