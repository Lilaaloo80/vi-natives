---
ns: PED
confidence: rage.tools estimate low
---
## _SET_GROUP_FORMATION_ROLE

```c
// 0xE949B37B74251850
void _SET_GROUP_FORMATION_ROLE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD6F50",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped's group comp -> its latest group (array 1499fcb78), int +0x1030 (near formation fields _CREATE_PED_GROUP_WITH_FORMATION sets). clubmeet passes 0 after each SET_PED_AS_GROUP_MEMBER. Window GLOBAL_PED_BEHAVIOUR..FORMATION_SPACING."
}
```
