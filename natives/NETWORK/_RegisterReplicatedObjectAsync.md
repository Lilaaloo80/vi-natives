---
ns: NETWORK
aliases: ["_REGISTER_REPLICATED_SCRIPT_OBJECT"]
confidence: rage.tools r1-medium
---
## _REGISTER_REPLICATED_OBJECT_ASYNC

```c
// 0xDD0A6164C4CC9BD9
Any _REGISTER_REPLICATED_OBJECT_ASYNC(Any p0, Hash p1, Any p2, Any p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04C161B0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Returns async Task<bool>; scripts key it by class+script+instance hash, await it, then call _IS_REPLICATED_OBJECT_REGISTERED/_NETWORK_SET_REPLICATED_OBJECT_FLAGS on the object. Noun aligned with those and _UNREGISTER_REPLICATED_OBJECT; Refresh<x<RemoveAll."
}
```
