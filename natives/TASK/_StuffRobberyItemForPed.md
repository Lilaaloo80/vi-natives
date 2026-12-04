---
ns: TASK
aliases: ["_SUB_TASK_PED_WITH_ENTITY"]
confidence: rage.tools iter1-medium
---
## _STUFF_ROBBERY_ITEM_FOR_PED

```c
// 0xA7EBF496566D6210
void _STUFF_ROBBERY_ITEM_FOR_PED(Ped p0, int p1, Hash p2, int p3, int p4, Object p5, Ped p6, Hash p7, float p8, BOOL p9);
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

## Research
```json
{
 "rva": "0x04465080",
 "calls": 27,
 "arg_cells": 13,
 "return_cells": 0,
 "evidence": "0x04465080->0x0447b930 checks mode<3, resolves robbery item (site,type,index,obj) via 0x1417ac740, builds task 0x143444220 and dispatches ScriptTaskTypes 105 (0x69, _0x6835BD11). cashiercooperates/compound scripts hand/bag till items; sorts between _STROLL_ and _SUB_VOLUME_."
}
```
