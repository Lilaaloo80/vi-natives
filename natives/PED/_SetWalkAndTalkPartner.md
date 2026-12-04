---
ns: PED
aliases: ["_SET_TASK_TARGET_PED", "_SET_PED_CONVERSATION_PARTNER"]
confidence: rage.tools iter1-medium
---
## _SET_WALK_AND_TALK_PARTNER

```c
// 0x5360C148C87FE2BC
void _SET_WALK_AND_TALK_PARTNER(Ped p0, Ped p1, Vector3 p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BDBC80",
 "calls": 6,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x04BDBC80->0x04BDF090->0x04BDF160 builds target ref for ped+partnerPed with 2-cell offset and activates slot 3 on comp 0x25 +0xFF0 (cleared by _CLEAR_SCRIPTED_PED_STATE); called after TASK_LEAD_AND_CONVERSE beside _SET_WALK_AND_TALK_STYLE; fits SetWalk..SetWan window."
}
```
