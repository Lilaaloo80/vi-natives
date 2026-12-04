---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_GUARD_DEFENSIVE_AREA

```c
// 0x89453293E0364CC6
void _TASK_GUARD_DEFENSIVE_AREA(Ped p0, Volume p1, Vector3 p2, float p3, float p4, int p5);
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
 "rva": "0x044C6940",
 "calls": 5,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "0x044C6940->0x044e4ad0: ScriptTaskTypes[0x5f] SCRIPT_TASK_GUARD_DEFENSIVE_AREA; resolves Volume + Vector3 defendPosition (GET_VOLUME_COORDS in gunnut.cs) + heading[0..2pi] + patrolProximity + duration*0.001; exact RDR3 _TASK_GUARD_DEFENSIVE_AREA match."
}
```
