---
ns: OBJECT
aliases: ["_HIDE_OBJECT"]
confidence: rage.tools estimate low
---
## _HIDE_OBJECT_WHEN_DETACHED

```c
// 0x832176EF02C98921
void _HIDE_OBJECT_WHEN_DETACHED(Object p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C14070",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (object,bool) -> object component (SharedBy60, same flag word +0x304 as _SET_OBJECT_KICKABLE) bit 29 = toggle; set 1 after physics is activated on a dropped object, 0 when the player takes it. Window HAS_OBJECT_BEEN_BROKEN..IS_COMMERCE_*; noun a guess."
}
```
