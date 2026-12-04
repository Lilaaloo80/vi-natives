---
ns: MISC
aliases: ["_GET_NUMBER_OF_CUSHIONS_HIT_BEFORE_BALL"]
confidence: rage.tools iter2-medium
---
## _GET_NUMBER_OF_CUSHIONS_HIT_BEFORE_BALL_CONTACT

```c
// 0x767DF28F7ACBEBBB
int _GET_NUMBER_OF_CUSHIONS_HIT_BEFORE_BALL_CONTACT(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E86A70",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Same pool ball record: counts zero contact lanes of events before eventIndex; script passes cue ball 0 and the index from _GET_BALL_FIRST_CONTACT_EVENT and sets a bonus flag when >=3 (kick shot)."
}
```
