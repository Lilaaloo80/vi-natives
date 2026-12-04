---
ns: SCRIPT
aliases: ["_REGISTER_ON_SAVE_DATA_LOADED", "_REGISTER_SAVE_DATA_LOADED_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _REGISTER_SAVE_DATA_CALLBACK

```c
// 0x06553FFF8EA70F66
void _REGISTER_SAVE_DATA_CALLBACK(Any p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0450B2E0",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(delegate, category): stores {category, script id, delegate} in list 147bc4788, or 147bc4798 for category bit 0x10; the two _RESET_*SAVE_DATA_REGISTRATIONS free those lists. Called after _REGISTER_SAVE_DATA_STRUCT with the same category."
}
```
