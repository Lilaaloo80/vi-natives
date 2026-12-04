---
ns: NETWORK
confidence: rage.tools iter2-stub
---
## _IS_REPLICATED_OBJECT_REGISTERED

```c
// 0x217B4D9EE3A7E6BB
BOOL _IS_REPLICATED_OBJECT_REGISTERED(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C143E0",
 "calls": 32,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Stub: always returns 0. Scripts test it after _REGISTER_REPLICATED_SCRIPT_OBJECT_ASYNC succeeds (then set flags 0xB844) and before 0xE62A on cleanup. Sorts IsReplicatedObjectLocal..LogCameraAction."
}
```
