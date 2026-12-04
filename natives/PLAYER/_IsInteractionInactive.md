---
ns: PLAYER
confidence: rage.tools estimate low
---
## _IS_INTERACTION_INACTIVE

```c
// 0x3960C73EA0A64600
BOOL _IS_INTERACTION_INACTIVE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04502F40",
 "calls": 30,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: CPlayerAction handle -> +0x80 != 1 (false if no action); scripts skip _HOLD_INTERACTION when true, read beside _IS_INTERACTION_DISABLED (+0x78). Which state 1 is, guessed. Sorts GroupValid < x < Ready."
}
```
