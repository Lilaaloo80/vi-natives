---
ns: MISC
aliases: ["_PLACEMENT_SET_ACTIVE"]
confidence: rage.tools iter2-medium
---
## _PLACE_POOL_BALLS

```c
// 0x0C684A9E1350568E
void _PLACE_POOL_BALLS(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E8E9D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Pool game table 149dc5d20 (as _SET_POOL_BALL_POSITION/_HIT_POOL_CUE_BALL): rebuilds cushion shapes and sets the 16 ball states, from the rack layout when false, from the ball entities' transforms when true; script builds ball list 1..15 first"
}
```
