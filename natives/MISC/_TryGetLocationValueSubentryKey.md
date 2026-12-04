---
ns: MISC
aliases: ["_TRY_GET_LOCATION_VECTOR", "_TRY_GET_LOCATION_VALUE_SUBENTRY_AT_INDEX"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_VALUE_SUBENTRY_KEY

```c
// 0x1F92EB6E86D71533
BOOL _TRY_GET_LOCATION_VALUE_SUBENTRY_KEY(int p0, Hash p1, int p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x0450A190",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: 142b325d0 (id,key) link entry, out = first int of 0x18-stride element index when in range; shared loops i < 0x9615 and pairs it with 0x7BD2's int array. Before _TRY_GET_LOCATION_ZONE_CATEGORY."
}
```
