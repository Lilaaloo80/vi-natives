---
ns: TASK
aliases: ["_SET_SCENARIO_POINT_IN_USE", "_SET_SCENARIO_POINT_ENABLED"]
confidence: rage.tools iter1-high
---
## _SET_SCENARIO_POINT_PED_SPAWNING

```c
// 0x9AC9E12458B86049
void _SET_SCENARIO_POINT_PED_SPAWNING(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044628E0",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044628E0->0x0447eba0 looks up scenario point in 0x14ab5d000, writes !allowSpawning to bit 27 of +0x50 (CScenarioPointFlags__Flags::NoSpawn), and spatially re-registers on true (0x1452c6a60/0x1404bdf60). Called in clublaunchparty/clubscuffle/lifeguardtower; sorts M..R."
}
```
