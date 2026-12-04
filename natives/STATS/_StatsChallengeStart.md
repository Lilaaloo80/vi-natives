---
ns: STATS
aliases: ["_STATS_TRACKING_START", "_STATS_ACTIVITY_START"]
confidence: rage.tools iter2-medium
---
## _STATS_CHALLENGE_START

```c
// 0x98D4E85898651331
void _STATS_CHALLENGE_START(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04464AF0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(int,int,int) -> 143334780 message 0xbe; 0x9EDAAB12 passes the challenge's three ids then sets the started flag that CANCEL/END_WITH_* clear; shooting range items are typed Hash('challenge') with medals"
}
```
