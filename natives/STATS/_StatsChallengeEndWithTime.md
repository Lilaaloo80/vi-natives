---
ns: STATS
aliases: ["_STATS_TRACKING_FAIL", "_STATS_ACTIVITY_FAIL"]
confidence: rage.tools iter2-medium
---
## _STATS_CHALLENGE_END_WITH_TIME

```c
// 0xF964E54E33F24502
void _STATS_CHALLENGE_END_WITH_TIME(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04464A50",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(byte, int) -> 143334980(medal, 0, value); 0x9EDAAB12 timed path reads best medal 0x88B7A27F and best time 0x28C2AE44 (default 300000 ms) before calling it, then clears the started flag; twin of END_WITH_SCORE"
}
```
