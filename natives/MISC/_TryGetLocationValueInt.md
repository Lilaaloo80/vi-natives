---
ns: MISC
aliases: ["TUNABLE_TRY_GET_STRING"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_VALUE_INT

```c
// 0x4120447EF3E09F9E
BOOL _TRY_GET_LOCATION_VALUE_INT(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0450A070",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: flow_routes +0x28/+0x30 32-byte node records bsearched by id, out = int +8 (record +0xc is 0xC1C1); Method_11 of the flow-routes class."
}
```
