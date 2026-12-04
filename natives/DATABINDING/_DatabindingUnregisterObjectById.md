---
ns: DATABINDING
aliases: ["_UNREGISTER_DATA_REQUEST", "_DATABINDING_UNREGISTER_FIELD"]
confidence: rage.tools iter2-medium
---
## _DATABINDING_UNREGISTER_OBJECT_BY_ID

```c
// 0xEB1A870A7237E037
void _DATABINDING_UNREGISTER_OBJECT_BY_ID(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE410",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Looks id up in binding map 0x149e24948/950 (0x18 slots) that _REGISTER_OBJECT fills and erases it with FUN_1444ce8a0, the eraser _DATABINDING_UNREGISTER_OBJECT uses; block sorts without DATABINDING_, ObjectById before Object"
}
```
