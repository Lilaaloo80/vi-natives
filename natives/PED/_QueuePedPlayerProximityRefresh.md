---
ns: PED
aliases: ["_READY_PED_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _QUEUE_PED_PLAYER_PROXIMITY_REFRESH

```c
// 0xD8D8F1CE7E5BC02B
void _QUEUE_PED_PLAYER_PROXIMITY_REFRESH(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04504830",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if ped and local player are within 200 m runs 14284eb40 (task/motion refresh) on both, then sets state 0x23 at +0x5d0 of an interaction task (helper of _HANDOVER_ITEM_TO_PED) on either; called once after creating a perschar ped."
}
```
