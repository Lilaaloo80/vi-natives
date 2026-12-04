---
ns: TASK
aliases: ["_SET_SCENARIO_POINT_ACCESSIBLE"]
confidence: rage.tools iter1-medium
---
## _SET_SCENARIO_POINT_ALLOW_ATTRACTION

```c
// 0x553C103F196025BF
void _SET_SCENARIO_POINT_ALLOW_ATTRACTION(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044627F0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044627F0->0x0447ec40 resolves 2-cell scenario point in 0x14ab5d000 and writes !toggle to bit 25 of +0x50 (CScenarioPointFlags::NoAttraction in parser schema; cf. bit 24 MissionCritical, bit 27 NoSpawn) (3/0). robberboatchase.cs:3011 passes 0 beside _SET_SCENARIO_POINT_ACTIVE."
}
```
