---
ns: STATS
aliases: ["_STAT_GOLF_ROUND_TIME"]
confidence: rage.tools iter2-medium
---
## _STAT_GOLF_SHOT_DISTANCE

```c
// 0x2A136AFB59D3DF0C
void _STAT_GOLF_SHOT_DISTANCE(Hash p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04463950",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts golf message 0xb7 (int+float); golf program passes course hash and the ball's distance from its start (f_58, best kept in f_54) once the ball lands. Sorts ROUND_STARTED<x<STROKES_FOR_HOLE"
}
```
