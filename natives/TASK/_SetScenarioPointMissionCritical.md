---
ns: TASK
aliases: ["_SET_SCENARIO_POINT_EXCLUSIVE", "_SET_SCENARIO_POINT_AVAILABLE"]
confidence: rage.tools iter1-high
---
## _SET_SCENARIO_POINT_MISSION_CRITICAL

```c
// 0x43E850F1523BAFEF
void _SET_SCENARIO_POINT_MISSION_CRITICAL(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04462890",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04462890->0x0447ec00 looks up scenario point in mgr 0x14ab5d000 and sets bit 24 of +0x50 (CScenarioPointFlags__Flags::MissionCritical, verified via _TASK_SET_SCENARIO_POINT_FLAG). Called in getganado/introbankaccount/lifeguardtower; sorts between Active and Radius."
}
```
