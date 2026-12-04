---
ns: SCRIPT
aliases: ["PLAYER_RELEASE_CONTROL_LOCK", "_ADD_REF_TO_SCRIPT_RESOURCE"]
confidence: rage.tools iter2-medium
---
## _ADD_REF_TO_TRACKED_CALLBACK

```c
// 0x93E73E756813D1D1
void _ADD_REF_TO_TRACKED_CALLBACK(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FC080",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "finds the id in 0x18-byte table 147bc4e38 (filled by 0x1B4F, read by _FIND_SCRIPT_HANDLER) and increments its count +8; shared.cs calls it after caching a weak reference keyed by the id; 0x43DE decrements"
}
```
