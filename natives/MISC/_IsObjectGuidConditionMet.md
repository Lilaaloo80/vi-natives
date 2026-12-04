---
ns: MISC
aliases: ["_IS_OBJECT_GUID_IN_STATE"]
confidence: rage.tools iter2-medium
---
## _IS_OBJECT_GUID_CONDITION_MET

```c
// 0xE540D30EBBB22BDE
BOOL _IS_OBJECT_GUID_CONDITION_MET(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A891E0",
 "calls": 15,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Same GUID map lookup and condition evaluator as 0xEADD without the reason out. Scripts proceed only when true: (guid,2) after _TRY_GET_SPAWN_POINT_FOR_GUID kind 2, (guid,0) after _IS_ENABLED_FOR_GUID. Window IS_NITROUS_ACTIVE..IS_PED_ARMED."
}
```
