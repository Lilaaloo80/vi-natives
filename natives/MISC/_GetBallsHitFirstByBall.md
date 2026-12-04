---
ns: MISC
aliases: ["_GET_BALLS_POTTED_IN_POOL_SHOT"]
confidence: rage.tools iter1-high
---
## _GET_BALLS_HIT_FIRST_BY_BALL

```c
// 0x8456A4A63BF91AF7
int _GET_BALLS_HIT_FIRST_BY_BALL(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E84DA0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03E84DA0->0x143eb2f60 shares 0x143900ce0 with _GET_NUMBER_OF_BALLS_HIT_FIRST_BY_BALL, fills outBalls via 0x143900b60 with balls hit in ballIndex's first ball-ball contact event, returns count; 0x9EDAAB12.cs:34752 checks first-hit black/stripe/suit fouls"
}
```
