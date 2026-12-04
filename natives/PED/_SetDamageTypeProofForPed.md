---
ns: PED
aliases: ["_SET_DAMAGE_TYPE_IMMUNITY_FOR_PED", "_SET_DAMAGE_TYPE_PROOF"]
confidence: rage.tools r2-medium
---
## _SET_DAMAGE_TYPE_PROOF_FOR_PED

```c
// 0xBB571B3FB0D89FC1
void _SET_DAMAGE_TYPE_PROOF_FOR_PED(Ped p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD6260",
 "calls": 228,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(ped,type<19,bool) sets bit2 of +0xE8+type*0xC, read by getter 0xF206 _GET_DAMAGE_TYPE_PROOF_FOR_PED, cleared by 0x93FD; noun unified on PROOF. Fits SetDamageTypeEnabledForAttacker<x<SetPedDamageTypeModifier."
}
```
