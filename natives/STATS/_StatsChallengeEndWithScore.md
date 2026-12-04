---
ns: STATS
aliases: ["_STATS_TRACKING_END", "_STATS_ACTIVITY_COMPLETE"]
confidence: rage.tools iter2-medium
---
## _STATS_CHALLENGE_END_WITH_SCORE

```c
// 0x16F835B4613DC2DA
void _STATS_CHALLENGE_END_WITH_SCORE(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04464A00",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(byte, int) -> 143334980(medal, value, 0); twin _STATS_CHALLENGE_END_WITH_TIME fills the third slot; 0x9EDAAB12 maps medal tier 1..3 -> 2..4, compares the score to the best and clears the started flag"
}
```
