---
ns: ENTITY
confidence: rage.tools iter1-medium
---
## _SET_EXTRA_ITEM_FOR_CARRIABLE

```c
// 0x6DDF1206165E7BFC
void _SET_EXTRA_ITEM_FOR_CARRIABLE(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15150",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C15150->143c25640 requires comp 0x21 (1450da490) with slots +0x230..+0x278 populated, builds UNK_1465a3d00 from itemData and calls 141bdfe70(ent,&d,0xff,0,1); shared.cs calls as 0x11F7 carriable twin; not SET_ENTITY_WATER_REFLECTION_FLAG."
}
```
