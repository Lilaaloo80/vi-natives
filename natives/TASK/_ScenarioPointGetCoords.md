---
ns: TASK
aliases: ["_GET_SCENARIO_POINT_COORDS"]
confidence: rage.tools iter1-high
---
## _SCENARIO_POINT_GET_COORDS

```c
// 0xDE9F8FD657BAD22C
Vector3 _SCENARIO_POINT_GET_COORDS(Entity scenarioPoint, BOOL worldSpace);
```

## Parameters
* **scenarioPoint**:
* **worldSpace**:

## Return value

## Research
```json
{
 "rva": "0x04461E80",
 "calls": 220,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "0x04461E80->0x020f3110 resolves 2-cell scenario point in 0x14ab5d000 and returns packed Vector3 pos (transformed by attached entity matrix if bool set, 3/2, 220 calls). Renamed from RDR3 _GET_SCENARIO_POINT_COORDS to fit C++ ScenarioPoint* slot before DOES_SCENARIO_POINT_EXIST. [RDR2 same native: _GET_SCENARIO_POINT_CO"
}
```
