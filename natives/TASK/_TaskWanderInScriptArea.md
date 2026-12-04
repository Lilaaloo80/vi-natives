---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_WANDER_IN_SCRIPT_AREA

```c
// 0xDC0D9CA87A56EFA0
void _TASK_WANDER_IN_SCRIPT_AREA(Ped p0, int p1, float p2, float p3, BOOL p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044CA6A0",
 "calls": 37,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x044CA6A0->FUN_1444d5390 resolves scriptArea via FUN_144f1f810(table 0x14ab5d230), builds wander task via FUN_1438aed50(optionally wrapped in scenario wander), dispatches ScriptTaskTypes[0xf9]=SCRIPT_TASK_WANDER_IN_VOLUME; span-1 window (WANDER_IN_AREA..WANDER_IN_VOLUME)."
}
```
