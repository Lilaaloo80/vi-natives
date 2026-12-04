---
ns: PED
confidence: rage.tools iter2-medium
---
## _CHECK_PED_COMBAT_STATE

```c
// 0x6428F39CE8F198F5
BOOL _CHECK_PED_COMBAT_STATE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BC7620",
 "calls": 114,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped,int 0..3) -> bit state+7 of bitset +0x10 of the ped combat component (also used by _CLEAR_PED_COMBAT_STYLE); 114 calls, states 0/1 beside IS_PED_GOING_INTO_COVER and IS_PED_IN_COMBAT. Window ChangePedStamina..Clean"
}
```
