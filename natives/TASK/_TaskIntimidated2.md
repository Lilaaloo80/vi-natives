---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_INTIMIDATED_2

```c
// 0xE88E5D776CC533E5
BOOL _TASK_INTIMIDATED_2(Ped p0, Ped p1, int p2, BOOL p3, BOOL p4, BOOL p5, BOOL p6, BOOL p7);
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

## Return value

## Research
```json
{
 "rva": "0x044C6CE0",
 "calls": 310,
 "arg_cells": 10,
 "return_cells": 1,
 "evidence": "0x044C6CE0->0x044e3d10: ScriptTaskTypes[0x6a] SCRIPT_TASK_INTIMIDATED; takes victim+attacker peds, reactionType int, and 5 bool flags, returning BOOL; matches RDR3 _TASK_INTIMIDATED_2 in window TASK_HELI_MISSION..TASK_INVESTIGATE (310 calls)."
}
```
