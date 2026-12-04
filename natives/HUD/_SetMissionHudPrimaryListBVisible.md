---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PRIMARY_LIST_B_VISIBLE

```c
// 0x3762FC4AB11922A4
void _SET_MISSION_HUD_PRIMARY_LIST_B_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDE30",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, bool +0x19b; shared.cs sets 1 when second list (f_18) is empty before its first entry. Twin of A863 (+0x19a). Order LIST_A<x<PROGRESS_VISIBLE."
}
```
