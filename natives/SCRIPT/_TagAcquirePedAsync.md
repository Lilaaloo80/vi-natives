---
ns: SCRIPT
aliases: ["_SYNC_UPDATE_ASYNC", "_SYNC_WAIT_FOR_TAG_PED_ASYNC"]
confidence: rage.tools iter2-medium
---
## _TAG_ACQUIRE_PED_ASYNC

```c
// 0xDE519674CF96B70D
Any _TAG_ACQUIRE_PED_ASYNC(Any p0, Any p1, Any p2, Any p3, Any p4, Any p5, Any p6, int p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Return value

## Research
```json
{
 "rva": "0x04465A60",
 "calls": 2,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "6-cell tag spec {tag hash, scope, coords}, token, type handle -> awaitable Ped; reads the _TAG_GET_PED_DATA record (1429f3be0) and ped-create code; story000 awaits it. Window SYNC_TRY..TAG_ACTIVATE_SCOPE keeps TAG_A*; verb inferred"
}
```
