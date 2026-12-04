---
ns: STATS
confidence: rage.tools iter2-medium
---
## _STAT_GOLF_HOLE_COMPLETE

```c
// 0x27AE1A7DF77AC763
void _STAT_GOLF_HOLE_COMPLETE(Hash p0, Hash p1, BOOL p2, int p3, int p4, int p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x044637E0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Posts golf hole message 0xb6 with final flag 1; golf program passes the hole hash from an 18-case switch, strokes f_1CC, then sets the hole's completed bit. Twin of _STAT_GOLF_STROKES_FOR_HOLE (same message, flag 0). Sorts FISH_WEIGHED<x<ROUND"
}
```
