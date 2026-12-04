---
ns: PLAYER
aliases: ["_SET_PROTAGONIST_RELATIONSHIP_LEVEL_LOWER_BOUND"]
confidence: rage.tools r1-high
---
## _SET_RELATIONSHIP_VALUE_LOWER_BOUND

```c
// 0x2A5FB5EBF1CD7145
void _SET_RELATIONSHIP_VALUE_LOWER_BOUND(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045088B0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Manager +0x18c = value: the floor _SET_RELATIONSHIP_VALUE clamps +0x17c to (the int _GET_RELATIONSHIP_VALUE returns); _CLEAR_* resets it to 0. Noun now matches the getter; order State < ValueLowerBound < ValueUpperBound < Value holds."
}
```
