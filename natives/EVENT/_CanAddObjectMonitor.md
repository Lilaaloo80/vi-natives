---
ns: EVENT
aliases: ["_CAN_ADD_OWNED_ENTITY"]
confidence: rage.tools iter2-medium
---
## _CAN_ADD_OBJECT_MONITOR

```c
// 0xE53F76C4D9FAB147
BOOL _CAN_ADD_OBJECT_MONITOR(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C05F40",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(entity)->bool: true when the 12-byte sorted table 0x147bc4f40 holds <128 entries or already holds the entity id (id helper 1429e11e0 shared with _ADD_OBJECT_MONITOR). Scripts gate _ADD_OBJECT_MONITOR(obj,1,1) on it. Sorts _CACHE_SPAWN..<x<_CAN_PED.."
}
```
