---
ns: STATS
aliases: ["_STATS_TRACKING_RANGE", "_STATS_ACTIVITY_SET_RESULT"]
confidence: rage.tools estimate low
---
## _STATS_CHALLENGE_NEW_BEST

```c
// 0x185C7A594EA92E29
void _STATS_CHALLENGE_NEW_BEST(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04464AA0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (int,int,int) -> 143334880 message 0xbf; 0x9EDAAB12 calls it only when the medal beats the saved one or the time beats the best, passing three ids of the challenge record, just before END_WITH_*"
}
```
