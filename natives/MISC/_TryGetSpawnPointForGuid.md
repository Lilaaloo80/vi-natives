---
ns: MISC
confidence: rage.tools estimate low
---
## _TRY_GET_SPAWN_POINT_FOR_GUID

```c
// 0xBDC5878F83A3A124
BOOL _TRY_GET_SPAWN_POINT_FOR_GUID(Entity p0, int p1, Any* p2, Any* p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04A96960",
 "calls": 4,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: zeroes outs, guid -> content map 14a922c08 entry, 141fc5960(entry, kind) child gives id +0x20, position, heading; player-switch script tries kind 2. Between _TRY_GET_RECORD_VALUE and _TRY_GET_STATE_FOR_GUID."
}
```
