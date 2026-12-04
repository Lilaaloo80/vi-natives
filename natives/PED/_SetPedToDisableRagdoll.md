---
ns: PED
aliases: ["SET_PED_UPPER_BODY_DAMAGE_ONLY", "_SET_PED_TREAT_AS_CLIMBABLE", "_SET_PED_USE_KINEMATIC_PHYSICS"]
confidence: rage.tools iter2-medium
---
## _SET_PED_TO_DISABLE_RAGDOLL

```c
// 0xAA6EFD3E734DAAC3
void _SET_PED_TO_DISABLE_RAGDOLL(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDA8E0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Writes the bool to +0x58c of ped ragdoll component 0x38 (as SET_PED_CAN_RAGDOLL). Called (ped,1) right after SET_PED_CAN_RAGDOLL(false). RDR2 _SET_PED_TO_DISABLE_RAGDOLL has the same call shape; fits window."
}
```
