---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_HELD_ITEM_USES

```c
// 0xD792AE61AEF08048
BOOL _GET_HELD_ITEM_USES(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0AE40",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: out=-1, then comp 0x21 (1450da490) item check, out=signed byte +0x528, true. moteldrink tests a drink entity NOT attached to player, skips when <=0; could be a slot index. Gang..Index window; kept prior noun."
}
```
