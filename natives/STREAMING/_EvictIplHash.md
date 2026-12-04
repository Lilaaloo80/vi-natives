---
ns: STREAMING
aliases: ["ENABLE_SCRIPT_BRAIN_SET"]
confidence: rage.tools estimate low
---
## _EVICT_IPL_HASH

```c
// 0x34C4F8991623E404
void _EVICT_IPL_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04468CD0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 14446bbf0 finds the 64-bit IPL hash in set 149df7930 (shared with _RELEASE/_UNLOAD_IPL_HASH), clears its pending flag and queues (key,0) on list 149df7990; native.cs wraps it after REMOVE_IPL_HASH. Sorts DOES_SCRIPT.. < x < FACTION_.."
}
```
