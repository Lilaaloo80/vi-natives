---
ns: OBJECT
aliases: ["_IS_OBJECT_THROWABLE"]
confidence: rage.tools iter1-medium
---
## _IS_DYNAMIC_OBJECT

```c
// 0x1FC35DBBC3E4B1EF
BOOL _IS_DYNAMIC_OBJECT(Object p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD40A0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03CD40A0->0x145dad610 resolves Object via ResolveObjectRef and tests type/extension descriptor 0x1492dfb50 via 0x144e8f2f0; story000 tests colliding CObjects alongside 0xB462B7D1CCF5FD3E; old _IS_OBJECT_THROWABLE broke IS_DOOR_CLOSED..IS_FIRST_PERSON_AIM_CAM_ACTIVE."
}
```
