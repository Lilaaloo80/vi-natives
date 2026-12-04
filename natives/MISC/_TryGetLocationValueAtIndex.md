---
ns: MISC
aliases: ["_TRY_GET_LOCATION_VALUE"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_VALUE_AT_INDEX

```c
// 0x48C6960883FA7617
BOOL _TRY_GET_LOCATION_VALUE_AT_INDEX(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0450A010",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: flow_routes node record by location id: copies its int array, out = tmp[index] when in range; shared loops i < 0xEA6D(id). Order forces TryGetLocation (after TRAIT_AT_INDEX, before ZONE_CATEGORY)."
}
```
