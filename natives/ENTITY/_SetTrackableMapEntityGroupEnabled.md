---
ns: ENTITY
aliases: ["_SET_TRACK_MODEL_INSTANCES", "_SET_TOWN_PROP_GROUP_ACTIVE"]
confidence: rage.tools estimate low
---
## _SET_TRACKABLE_MAP_ENTITY_GROUP_ENABLED

```c
// 0x2182A6CDBAE7E971
void _SET_TRACKABLE_MAP_ENTITY_GROUP_ENABLED(Any p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16670",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 64-bit group hash (table 149df7928, as IPL-hash natives) -> map entities (14a024230); TRUE adds extension 14999b2ec and registers a focus descriptor (focus registrar 1400b9980), FALSE removes it (as _REMOVE_MAP_ENTITY_EXTENSION). Hint cam <500m."
}
```
