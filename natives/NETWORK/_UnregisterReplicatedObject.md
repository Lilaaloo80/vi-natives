---
ns: NETWORK
aliases: ["_NETWORK_UNREGISTER_REPLICATED_OBJECT", "_RELEASE_SCRIPT_HANDLE"]
confidence: rage.tools iter2-stub
---
## _UNREGISTER_REPLICATED_OBJECT

```c
// 0xE62A9E552D9C4407
void _UNREGISTER_REPLICATED_OBJECT(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C180E0",
 "calls": 16,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stub: empty body taking one cell. worldevents calls it only when 0x217B reports the object registered, while removing it from its slot maps; twin of the register call. Unsorted tail sub-block after NETWORK_TRY_ACCESS_TUNABLE_INT_HASH."
}
```
