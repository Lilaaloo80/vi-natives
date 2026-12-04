---
ns: ENTITY
aliases: ["_GET_IS_FIXED_IN_PLACE"]
confidence: rage.tools estimate low
---
## _GET_IS_PICKED_UP

```c
// 0x57979A4864FDF531
BOOL _GET_IS_PICKED_UP(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B370",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: entity +0x37 bit0, or 144ef4040 per-type held bits, or object comp +0x14. Core 144f662d0 is shared with _DELETE_CARRIABLE, MAKE_OBJECT_NOT_CARRIABLE, _IS_ENTITY_IN_ITEM_INTERACTION (in-use test); script skips a carriable when true."
}
```
