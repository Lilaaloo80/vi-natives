---
ns: SCRIPT
aliases: ["_REGISTER_SAVE_DATA_CALLBACKS"]
confidence: rage.tools iter2-medium
---
## _REGISTER_SAVE_DATA_STRUCT

```c
// 0x10440F8E0FE74B32
void _REGISTER_SAVE_DATA_STRUCT(Any p0, Any p1, int p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x0450B390",
 "calls": 110,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(delegate, delegate, category, typeof(*SaveData)) -> thunk 1417b6790 (flag byte 1) -> 1417b67b0 -> 1417b6800 registers both delegates for the type; 110 calls (ShopOverrideSaveData...). Twin 0x4EA8 passes flag 0."
}
```
