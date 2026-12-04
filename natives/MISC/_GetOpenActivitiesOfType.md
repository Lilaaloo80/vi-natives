---
ns: MISC
aliases: ["_GET_PATROL_STATE_FOR_ENTITY", "_GET_OBJECT_LIST_FOR_CATEGORY"]
confidence: rage.tools estimate low
---
## _GET_OPEN_ACTIVITIES_OF_TYPE

```c
// 0xAE0CB4A1F40EDF81
int _GET_OPEN_ACTIVITIES_OF_TYPE(int p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A84EF0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: byte type keys map 0x14a922da8 that _SET_ACTIVITY_TYPE_ENABLED fills; copies guids into a script array (16-byte slots), returns count. story000 enables type 4 then sorts the result by 0x2F6D. Noun guessed."
}
```
