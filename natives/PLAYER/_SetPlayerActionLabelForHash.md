---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_LABEL_FOR_HASH

```c
// 0x1932244C80CF42D2
void _SET_PLAYER_ACTION_LABEL_FOR_HASH(int p0, Any p1, Hash p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x045071F0",
 "calls": 18,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: queues command class 0xF318A98E on the action: copies a localized text plus a hash (Hash(\"group\"), 0x14253E66...) and int; its clear twin is 0xEB7B262E. Icon < x < NoLongerNeeded; the hash's role is unproven."
}
```
