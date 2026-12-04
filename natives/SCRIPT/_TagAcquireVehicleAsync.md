---
ns: SCRIPT
aliases: ["_SYNC_WRITE_ASYNC", "_SYNC_WAIT_FOR_TAG_VEHICLE_ASYNC"]
confidence: rage.tools iter2-medium
---
## _TAG_ACQUIRE_VEHICLE_ASYNC

```c
// 0xBAE974AEF471004C
Any _TAG_ACQUIRE_VEHICLE_ASYNC(Any p0, Any p1, Any p2, Any p3, Any p4, Any p5, Any p6, int p7);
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
 "rva": "0x04465AD0",
 "calls": 1,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "Same shape as 0xDE51 (spec {tag, 'main' scope, coords}, token, type) -> awaitable vehicle; reads the _TAG_GET_VEHICLE_DATA record (1429f61e0) and _CREATE_VEHICLE_FROM_SETUP_ASYNC code. Ped/vehicle twin; verb inferred"
}
```
