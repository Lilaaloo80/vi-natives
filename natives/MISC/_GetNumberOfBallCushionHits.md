---
ns: MISC
aliases: ["GET_PERSCHAR_ITEM_HASH"]
confidence: rage.tools iter2-medium
---
## _GET_NUMBER_OF_BALL_CUSHION_HITS

```c
// 0x8BAC713CC3A0E4B8
int _GET_NUMBER_OF_BALL_CUSHION_HITS(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E86940",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Pool manager 149dc5d20, per-ball record stride 0xbb90: filters contact events (0x90 each) and counts zero contact lanes over all; script counts balls with result>0 (break rail rule). Siblings _GET_BALLS_HIT_FIRST_BY_BALL, _GET_BALL_FIRST_CONTACT_EVENT."
}
```
