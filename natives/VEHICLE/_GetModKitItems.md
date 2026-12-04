---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _GET_MOD_KIT_ITEMS

```c
// 0x16622DEA083F0D14
BOOL _GET_MOD_KIT_ITEMS(Vehicle p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A84550",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: vehicle comp 0x1E item +0x2e0 looked up in vehicle item table 14a922f20; gathers items of each listed kit (+0x4c/+0x50) and direct list (+0x5c/+0x60) passing an unlock filter; shared then reads _GET_CURRENT_VEHICLE_ITEM."
}
```
