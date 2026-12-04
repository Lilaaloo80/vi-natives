---
ns: TASK
aliases: ["IS_SCENARIO_OCCUPIED"]
confidence: rage.tools iter1-high
---
## _IS_SCENARIO_OCCUPIED

```c
// 0x33332A5EA41F82F3
BOOL _IS_SCENARIO_OCCUPIED(Entity scenarioPoint, BOOL onlyUsersActuallyAtScenario);
```

## Parameters
* **scenarioPoint**:
* **onlyUsersActuallyAtScenario**:

## Return value

## Research
```json
{
 "rva": "0x04460230",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04460230->0x044826e0 resolves 2-cell scenario point in 0x14ab5d000 and scans ped pool 0x14abb6918 for users (distance check if bool set, 3/1). Takes point handle rather than GTA5/RDR3 (x,y,z,range,bool), so kept underscored; sorts before _IS_SCENARIO_POINT_ACTIVE."
}
```
