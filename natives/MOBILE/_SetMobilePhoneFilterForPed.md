---
ns: MOBILE
aliases: ["_UPDATE_PED_SELECTOR_PICK", "_SET_PED_IK_TARGET_FROM_PRESET"]
confidence: rage.tools iter2-medium
---
## _SET_MOBILE_PHONE_FILTER_FOR_PED

```c
// 0x76570C38C86DF1F3
void _SET_MOBILE_PHONE_FILTER_FOR_PED(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C17DC0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped, index): record index of the phone filter table 1476139c0 (count = _GET_MOBILE_PHONE_FILTER_COUNT), checked then written to the ped blackboard key 1476139b8 at priority 0x8000; out of range clears it like 0x9969. Unsorted subblock."
}
```
