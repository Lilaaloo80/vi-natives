---
ns: STATS
aliases: ["_STATS_TRACKING_UPDATE", "_STATS_ACTIVITY_UPDATE"]
confidence: rage.tools estimate low
---
## _STATS_CHALLENGE_UNLOCKED

```c
// 0x02F2A0E141F18198
void _STATS_CHALLENGE_UNLOCKED(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04464B40",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (int,int,int) -> 143334680 message 0xbd (sibling of 0xbe start, 0xbf); gamemodes shootingrange posts (id,0,0), (id,group,0), then (id,group,item) for each item the content collection holds"
}
```
