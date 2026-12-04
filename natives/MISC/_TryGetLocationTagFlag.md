---
ns: MISC
aliases: ["TUNABLE_TRY_GET_ENUM", "_TRY_GET_LOCATION_TAG_BOOL"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_TAG_FLAG

```c
// 0x6AB115D955C103DB
BOOL _TRY_GET_LOCATION_TAG_FLAG(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04509E90",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: flow_routes table +0x10/+0x18 (40-byte records) bsearch by id, out = byte at record +0x10. Method_8 of the flow-routes class. Order forces TryGetLocationS..Te (between SUBLOCATION_AT_INDEX and TEMPLATE)."
}
```
