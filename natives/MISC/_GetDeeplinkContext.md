---
ns: MISC
aliases: ["_GET_DEEPLINK_ID"]
confidence: rage.tools estimate low
---
## _GET_DEEPLINK_CONTEXT

```c
// 0xDDB2E05D1FB0A9F4
BOOL _GET_DEEPLINK_CONTEXT(Any* p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD14C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 2/1: if a pending deeplink record exists copies its dwords +0 (type; 4/5 set the awaiting flag) and +4 to *a,*b, else *a=-1; returns exists. Guarded by _HAS_QUEUED_DEEPLINK like GTA V GET_SCRIPT_ROUTER_CONTEXT after HAS_PENDING_SCRIPT_ROUTER_LINK."
}
```
