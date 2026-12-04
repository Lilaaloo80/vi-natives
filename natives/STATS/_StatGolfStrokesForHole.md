---
ns: STATS
aliases: ["_STAT_GOLF_SCORE_UPDATED"]
confidence: rage.tools estimate low
---
## _STAT_GOLF_STROKES_FOR_HOLE

```c
// 0x76FB2BE168F4C794
void _STAT_GOLF_STROKES_FOR_HOLE(Hash p0, Hash p1, BOOL p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044639A0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: posts the same hole message 0xb6 as _STAT_GOLF_HOLE_COMPLETE but last int 0 and flag 0; golf passes mode hash, hole hash, flag, player strokes and par, then compares strokes<=par. Window after SHOT_DISTANCE"
}
```
