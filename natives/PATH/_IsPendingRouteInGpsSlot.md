---
ns: PATH
aliases: ["_IS_ROUTE_IN_GPS_SLOT_PENDING"]
confidence: rage.tools r2-medium
---
## _IS_PENDING_ROUTE_IN_GPS_SLOT

```c
// 0x985F76BAEAD4B959
BOOL _IS_PENDING_ROUTE_IN_GPS_SLOT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0EE30",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(slot)->bool: GPS slot record byte +0x2fa10 || +0x2fa14 (request/compute flags); scripts start a route only when false. Was IS_ROUTE..PENDING, which sorts after next _IS_PREFETCH_FRUSTUM_VALID; IsNightTime<IsPending<IsPrefetch fits."
}
```
