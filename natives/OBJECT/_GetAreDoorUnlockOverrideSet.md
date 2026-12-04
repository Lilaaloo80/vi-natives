---
ns: OBJECT
aliases: ["_GET_ARE_DOOR_FLAG_SET"]
confidence: rage.tools estimate low
---
## _GET_ARE_DOOR_UNLOCK_OVERRIDE_SET

```c
// 0x5ABD65B978E27958
BOOL _GET_ARE_DOOR_UNLOCK_OVERRIDE_SET(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD0A50",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1; door record (140686700) bit 7 of byte +0x36. shared.cs counts a locked door as passable when this or _IS_BREACHABLE_DOOR holds. Sorts _GET_ARE_DOOR_PHYSICS_ACTIVE < x < _GET_ASSIGNED_LOCATION_SLOT_ID; flag meaning guessed."
}
```
