---
ns: PED
aliases: ["_SET_CONVERSATION_PED_VOICE"]
confidence: rage.tools estimate low
---
## _SET_CONTEXT_CONDITION_FOR_PED

```c
// 0x969EC4B3DBF5952A
void _SET_CONTEXT_CONDITION_FOR_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD6AB0",
 "calls": 34,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: hash to +0x138 of ped comp slot 0x40. roguedeputy: if ped active 969E(ped,0x18343833) else _CONDITION_ACTIVATE of the same hash, so a ped-scoped condition. Exec order CONTENT_LOCATION..CUSTOM_CAM forces SetCon(t>n)."
}
```
