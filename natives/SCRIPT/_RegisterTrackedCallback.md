---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _REGISTER_TRACKED_CALLBACK

```c
// 0x1B4FFB599E891ED5
void _REGISTER_TRACKED_CALLBACK(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x045051A0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "appends {id, key, refcount 0, thread id +0x348, delegate} to table 147bc4e38; shared.cs calls it with a fresh id and a delegate. Sort forces > _REGISTER_STANDALONE_INTERACTION, so not REGISTER_SCRIPT_HANDLER"
}
```
