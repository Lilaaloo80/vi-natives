---
ns: OBJECT
aliases: ["_SET_EFFECT_GROUP_ENABLED", "_SET_DYNAMIC_ENTITY_UPDATES_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_ENABLE_EXTRA_OBJECT_FLAGS

```c
// 0x2F6158CF3B9BB53C
int _SET_ENABLE_EXTRA_OBJECT_FLAGS(BOOL p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD7050",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1, returns 1; writes the enabled byte +8 of every child of manager 0x1492e0490, used only by _CLEAR_EXTRA_OBJECT_FLAG and 0xCE91. Scripts pass 0 before a scene, 1 after. Sorts DOOR_RATIO_TOWARDS_POSITION < x < _SET_ENCODED_DATE_TIME."
}
```
