---
ns: MISC
aliases: ["TUNABLE_TRY_GET_TEXT_LABEL_HASH"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_VALUE_PAIR_SECOND

```c
// 0x0872A3BC859C70FC
BOOL _TRY_GET_LOCATION_VALUE_PAIR_SECOND(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0450A130",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: same (id,key) flow_routes lookup as 0x67EA, out = int at record +4; Method_14 of the flow-routes class."
}
```
