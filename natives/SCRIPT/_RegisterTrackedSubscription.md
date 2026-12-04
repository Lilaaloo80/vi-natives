---
ns: SCRIPT
aliases: ["PREVENT_PLAYER_ACTION", "_REGISTER_TRACKED_CONTEXT_KEY"]
confidence: rage.tools estimate low
---
## _REGISTER_TRACKED_SUBSCRIPTION

```c
// 0xEE97F74570FB187B
void _REGISTER_TRACKED_SUBSCRIPTION(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045052C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 141731e30 hashes the client id into map 147bc4e40/48 and adds the key; shared adds (key, delegate) to its Dictionary<HashString,Delegate> then calls it; 0x3CEB removes it. Between _REGISTER_TRACKED_CLIENT and _REGISTER_WORLD_..."
}
```
