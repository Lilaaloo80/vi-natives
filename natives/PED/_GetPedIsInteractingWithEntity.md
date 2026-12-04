---
ns: PED
aliases: ["_GET_PED_IS_PERFORMING_ACTION"]
confidence: rage.tools iter2-medium
---
## _GET_PED_IS_INTERACTING_WITH_ENTITY

```c
// 0xCA018921C3D2107A
BOOL _GET_PED_IS_INTERACTING_WITH_ENTITY(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCCFC0",
 "calls": 18,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Motion component +0x1dc0 object: partner class 0x62C05182 in state 3..4, or class 0x918DBD5A with a live entity; same helpers as _GET_ENTITY_PED_IS_INTERACTING_WITH. Scripts OR it with GET_PED_IS_DOING_COMBAT_ROLL. Window GET_PED_IS_GRAPPLING..GET_PED_LASSO_*."
}
```
