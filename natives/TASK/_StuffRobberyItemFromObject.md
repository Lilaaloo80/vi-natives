---
ns: TASK
aliases: ["_SUB_TASK_PED_WITH_HASH"]
confidence: rage.tools iter1-medium
---
## _STUFF_ROBBERY_ITEM_FROM_OBJECT

```c
// 0xD582B233A47DC5D1
void _STUFF_ROBBERY_ITEM_FROM_OBJECT(Ped p0, Hash p1, int p2, int p3, Object p4, Ped p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x04465140",
 "calls": 1,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "0x04465140->0x0447b760 resolves object+robbery item via 0x1417ac7d0+0x14055a9a0, builds task 0x143462c70 or 0x14345f270 by item state, dispatches ScriptTaskTypes 166 (0xa6, _0xFE47EF12). criminalfail:4014 passes (ped,siteHash,2,0,0,0) before _TRIGGER_ROBBERY_ALERT_PEDS."
}
```
