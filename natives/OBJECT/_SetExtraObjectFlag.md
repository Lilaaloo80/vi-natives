---
ns: OBJECT
aliases: ["_SET_ENTITY_INTERACTABLE", "_SET_ENTITY_USE_FAR_DRAW"]
confidence: rage.tools iter2-medium
---
## _SET_EXTRA_OBJECT_FLAG

```c
// 0xCE912BD152B1B563
BOOL _SET_EXTRA_OBJECT_FLAG(Object p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD73B0",
 "calls": 47,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "3/1; resolves the object and sets bit n of its mask in manager 0x1492e0490, the bit _CLEAR_EXTRA_OBJECT_FLAG clears; returns whether it resolved. Scripts pass _GET_OBJECT_FROM_DOOR_HASH(..),1. Sorts _SET_ENTITY_PED_COMBAT_PROFILE < x < SET_FAR_DRAW_VEHICLES."
}
```
