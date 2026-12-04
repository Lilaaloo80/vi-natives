---
ns: TASK
aliases: ["_TASK_PUT_PED_DIRECTLY_INTO_COVER_FROM_COORDS"]
confidence: rage.tools iter1-high
---
## _TASK_PUT_PED_DIRECTLY_INTO_COVER_FROM_TARGET

```c
// 0x460656842075A7AA
void _TASK_PUT_PED_DIRECTLY_INTO_COVER_FROM_TARGET(Ped p0, Ped p1, Vehicle p2, Vector3 p3, Vector3 p4, int p5, BOOL p6, float p7, BOOL p8, BOOL p9, int p10, BOOL p11, BOOL p12, BOOL p13);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:
* **p9**:
* **p10**:
* **p11**:
* **p12**:
* **p13**:

## Research
```json
{
 "rva": "0x044C7C10",
 "calls": 19,
 "arg_cells": 19,
 "return_cells": 0,
 "evidence": "0x044C7C10->0x044e0340/0x044e0460: ScriptTaskTypes[0x9e] SCRIPT_TASK_PUT_PED_DIRECTLY_INTO_COVER_FROM_TARGET; accepts targetPed, targetVehicle, or targetCoords + coverCoords + cover opts; sits directly before TASK_PUT_PED_DIRECTLY_INTO_COVER. [RDR2 same native: _TASK_PUT_PED_DIRECTLY_INTO_COVER_FROM_COORDS] [RDR2 same "
}
```
