---
ns: TASK
aliases: ["_TASK_LEAD_PED_ALONG_ROUTE"]
confidence: rage.tools iter1-medium
---
## _TASK_LEAD_PED_WITH_SPEED

```c
// 0x593B20376E51EA4A
void _TASK_LEAD_PED_WITH_SPEED(Ped p0, Ped p1, Any p2, Any p3, Any p4, Any p5, Any p6, Any p7, Any p8, Any p9, Any p10, Any p11, Any p12, Any p13, Any p14, Any p15, Any p16, Any p17, Any p18, Any p19, Any p20, Any* p21);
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
* **p14**:
* **p15**:
* **p16**:
* **p17**:
* **p18**:
* **p19**:
* **p20**:
* **p21**:

## Research
```json
{
 "rva": "0x044C71F0",
 "calls": 1,
 "arg_cells": 24,
 "return_cells": 0,
 "evidence": "0x044C71F0->0x044e2b00->FUN_1444e2400: ScriptTaskTypes[0x74] SCRIPT_TASK_LEAD_AND_CONVERSE; twin of 0XC16F576B054990AC adding 1-cell speedSettings ptr parsed by SharedBy8_TaskFollowNavMeshToCoord (farmhouseemergency.cs); sorts before _TASK_LEAD_PED."
}
```
