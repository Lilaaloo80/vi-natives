---
ns: PED
aliases: ["_RESET_PED_BEHAVIOUR_FLAG", "_RESET_DAMAGE_TYPE_IMMUNITY_FOR_PED"]
confidence: rage.tools r2-medium
---
## _RESET_DAMAGE_TYPE_PROOF_FOR_PED

```c
// 0x93FD186DEF384C9D
void _RESET_DAMAGE_TYPE_PROOF_FOR_PED(Ped p0, int damageType);
```

## Parameters
* **p0**:
* **damageType**:

## Research
```json
{
 "rva": "0x04BD4B70",
 "calls": 27,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped,type<19) clears bit2 of +0xE8+type*0xC, the bit getter 0xF206 _GET_DAMAGE_TYPE_PROOF_FOR_PED reads and 0xBB57 sets; noun unified on PROOF. Fits ResetBodyPartArmourForPed<x<ResetEffectLevelForPed."
}
```
