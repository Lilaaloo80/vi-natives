---
ns: SCRIPT
aliases: ["_TAG_SPAWN_ASYNC"]
confidence: rage.tools estimate low
---
## _TAG_UPDATE_SCOPE_ASYNC

```c
// 0x8BA8C1C246006184
Any _TAG_UPDATE_SCOPE_ASYNC(Hash p0, Hash p1, Any p2, Any p3, Any p4);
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
 "rva": "0x044687D0",
 "calls": 228,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: (tag, scope, options, p3, typeof(Task<bool>)) -> 14446da20 returns a 64-bit awaitable on the same tag registry (142a05900) as 0xB3B3; scripts await it. Async form, sorts between the callback form and 0xB3B3; verb a guess"
}
```
