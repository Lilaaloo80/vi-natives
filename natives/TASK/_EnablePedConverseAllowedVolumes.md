---
ns: TASK
aliases: ["_ENABLE_PED_SEARCH_VOLUMES"]
confidence: rage.tools estimate low
---
## _ENABLE_PED_CONVERSE_ALLOWED_VOLUMES

```c
// 0xAE525813EE9C9927
void _ENABLE_PED_CONVERSE_ALLOWED_VOLUMES(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BE170",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: converse task 0xDD list +0x488 (volumes); pairs with 0x7615 ALLOWED_AREAS (+0x4b8), while EDAA (+0x478) pairs with 6BE8 BLOCKED_AREAS (+0x4a8). Scripts pass _TAG_GET_VOLUME arrays. Allowed/blocked split is a guess."
}
```
