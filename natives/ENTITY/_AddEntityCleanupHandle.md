---
ns: ENTITY
aliases: ["_ACTIVATE_VEHICLE_HANDLE_STUB"]
confidence: rage.tools iter2-stub
---
## _ADD_ENTITY_CLEANUP_HANDLE

```c
// 0x8800EF23D36DDD49
void _ADD_ENTITY_CLEANUP_HANDLE(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7E270",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Empty stub: takes the script lock and returns; one gamemodes teardown calls it beside stub 0xE375 (_ADD_OBJECT_CLEANUP_HANDLE) on two handles; name placed by order before _ADD_ENTITY_CLEARANCE_RADIUS"
}
```
