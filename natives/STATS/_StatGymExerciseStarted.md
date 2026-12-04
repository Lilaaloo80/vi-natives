---
ns: STATS
aliases: ["_STAT_HOBBY_CHALLENGE_STARTED"]
confidence: rage.tools iter2-medium
---
## _STAT_GYM_EXERCISE_STARTED

```c
// 0x2D863BDBD9D067A5
void _STAT_GYM_EXERCISE_STARTED(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04463AB0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts message 0xcd (gym, exercise) when an exercise begins; keysbossradarstation passes (0, joaat benchpress), the gym program func_2562CA/func_4228A6. Sorts EXERCISE_RESULT<x<_STAT_GYM_EXITED"
}
```
