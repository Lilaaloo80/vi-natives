---
ns: SCRIPT
aliases: ["_SYNC_STOP", "_SYNC_STOP_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _SYNC_STOP_MODELS_LOADED_CALLBACK

```c
// 0x5D7F2C20F8505C79
void _SYNC_STOP_MODELS_LOADED_CALLBACK(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04465930",
 "calls": 20,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Walks the callback list 147bd7978 that _REGISTER_MODELS_LOADED_CALLBACK appends to, matches type 0x23b7c2b4, this thread id (+0x2c, as 0x0E65 stores) and the delegate, removes it and its model requests. Sorts between _SYNC_SET_* and _SYNC_TAKE_*."
}
```
