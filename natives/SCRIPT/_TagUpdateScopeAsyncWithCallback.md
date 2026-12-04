---
ns: SCRIPT
aliases: ["_TAG_SPAWN_ASYNC_WITH_CALLBACK"]
confidence: rage.tools estimate low
---
## _TAG_UPDATE_SCOPE_ASYNC_WITH_CALLBACK

```c
// 0xCA5E5AA9990D1B5D
void _TAG_UPDATE_SCOPE_ASYNC_WITH_CALLBACK(Hash p0, Hash p1, Any p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04468700",
 "calls": 268,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: (tag, scope, option bytes, delegate) -> 14446ea40 wraps the delegate and calls 142a05f50 on the tag registry; callback form of 0x8BA8/0xB3B3 (scope = the hash _TAG_ACTIVATE_SCOPE takes). Sorts after _TAG_UNREGISTER_SCOPE_SPAWNED_CALLBACK; verb a guess"
}
```
