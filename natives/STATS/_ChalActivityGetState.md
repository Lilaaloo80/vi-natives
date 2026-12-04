---
ns: STATS
aliases: ["_CHAL_ACTIVATE_CHALLENGE"]
confidence: rage.tools estimate low
---
## _CHAL_ACTIVITY_GET_STATE

```c
// 0x2C61FA994B5D7377
int _CHAL_ACTIVITY_GET_STATE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCDD30",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: Hash -> byte state 0..5 via 14292e740 on manager 0x1499aa6b8 (also read by _SC_INBOX_CAN_CLAIM_REWARD). gamemodes tests >1 and Hash(specialedition) <5. Sorts _CAMERA_SET_SCRIPT_CONTROLLED_VIEW < x < CHAL_ADD_GOAL_PROGRESS_FLOAT_BY_SCORE_ID."
}
```
