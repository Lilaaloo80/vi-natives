---
ns: STATS
aliases: ["_STAT_HOBBY_CHALLENGE_PROGRESS"]
confidence: rage.tools iter2-medium
---
## _STAT_GYM_EXERCISE_RESULT

```c
// 0xE5DA754A18F1D809
void _STAT_GYM_EXERCISE_RESULT(Hash p0, Hash p1, int p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04463A50",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Posts message 0xce (gym, exercise, value, flag): exercise hashes are joaat benchpress/treadmill/pullup/dips/bike, value is reps/distance/time; bodybuilders and radar-station scripts call it at the end. Sorts GYM_ENTERED<x<EXERCISE_STARTED"
}
```
