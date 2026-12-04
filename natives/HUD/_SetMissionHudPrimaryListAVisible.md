---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PRIMARY_LIST_A_VISIBLE

```c
// 0xA863083947C9A379
void _SET_MISSION_HUD_PRIMARY_LIST_A_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDDE0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, bool +0x19a; shared.cs sets 1 when first list (f_10) is empty before appending its first entry. Twin of 3762 (+0x19b, second list)."
}
```
