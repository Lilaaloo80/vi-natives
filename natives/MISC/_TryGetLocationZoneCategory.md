---
ns: MISC
aliases: ["_TRY_GET_LOCATION_TYPE", "_UI_CONTEXT_GET_CONTROL_TYPE"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_ZONE_CATEGORY

```c
// 0xCD925ECB4523357F
BOOL _TRY_GET_LOCATION_ZONE_CATEGORY(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0450A1F0",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: map-1 twin of 0x382E in 149e24e78 (0x48 entries), out = byte +0x18, same 1..30 enum; scripts try it after 0x382E. Nothing UI-context in the code; ZONE is a guess, sorts after TRY_GET_LOCATION_VALUE_*."
}
```
