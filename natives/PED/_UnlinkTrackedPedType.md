---
ns: PED
aliases: ["SET_DEBUG_CAM_ACTIVE", "_UNLINK_ENTITY_GROUP"]
confidence: rage.tools estimate low
---
## _UNLINK_TRACKED_PED_TYPE

```c
// 0xC8464BDF931E95A6
void _UNLINK_TRACKED_PED_TYPE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD9AA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: for an active ped id (list 0x1492e1db0) enumerates the peds registered under it, undoes their per-entity state (143b28cd0/29140/987b60), then erases the id from lists 0x1492e1de0/0x1492e2808 data and set 0x1492e1dd0. shared.cs Method_5 (disable)."
}
```
