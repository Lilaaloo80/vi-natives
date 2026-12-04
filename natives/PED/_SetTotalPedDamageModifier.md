---
ns: PED
aliases: ["_SET_PED_BEHAVIOUR_SCALE", "_SET_AI_PED_DAMAGE_MODIFIER"]
confidence: rage.tools iter1-medium
---
## _SET_TOTAL_PED_DAMAGE_MODIFIER

```c
// 0xF14EF1058EFF53D6
void _SET_TOTAL_PED_DAMAGE_MODIFIER(Ped p0, float modifier);
```

## Parameters
* **p0**:
* **modifier**:

## Research
```json
{
 "rva": "0x04BDBBF0",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDBBF0->0x04BDF250 writes float to +0x20 of ped health/damage config (0x04BDD5B0, shared with _SET_DAMAGE_MODIFIER_FOR_WEAPON_GROUP); scripts pass 0/0.1/1.0 on enemies before combat (dirtracerfinale.cs); renamed from _SET_AI_PED_DAMAGE_MODIFIER to fit SetTotal window."
}
```
