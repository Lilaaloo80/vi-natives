---
ns: MISC
aliases: ["_GET_NUMBER_OF_BALLS_POTTED"]
confidence: rage.tools iter2-medium
---
## _GET_NUMBER_OF_BALLS_HIT_FIRST_BY_BALL

```c
// 0xB92F90AC7F21B6AD
int _GET_NUMBER_OF_BALLS_HIT_FIRST_BY_BALL(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E869A0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same pool ball record as 0x8BAC: popcount of contact lanes ==1 in the first event that has any; script calls it for ball 0 (cue) and fires foul callback 0x4ADFC4F0 when 0. Pairs with _GET_BALLS_HIT_FIRST_BY_BALL."
}
```
