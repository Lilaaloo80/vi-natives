---
ns: SCRIPT
aliases: ["_REQUEST_SCENARIO_TYPE_TASK", "_REQUEST_TASK_BY_ID"]
confidence: rage.tools iter2-high
---
## _REQUEST_SCRIPT_WITH_NAME_HASH_ASYNC

```c
// 0xC1D326E309B1F532
Any _REQUEST_SCRIPT_WITH_NAME_HASH_ASYNC(Hash p0, Any p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04461230",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Hash -> streaming module map 149dd7c48 (as _REQUEST_MODEL_ASYNC 7d10), refs it in the thread request list, returns a Task; shared.cs awaits it and on cancel calls SET_SCRIPT_WITH_NAME_HASH_AS_NO_LONGER_NEEDED(same hash). 3/1 like other _ASYNC."
}
```
