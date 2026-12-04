---
ns: WEAPON
confidence: rage.tools iter1-high
---
## _GIVE_WEAPON_COLLECTION_TO_PED

```c
// 0x338DA2FB7665FB50
void _GIVE_WEAPON_COLLECTION_TO_PED(Ped p0, Hash p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A87EA0",
 "calls": 610,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04A87EA0->0x0213c2c0: resolves CPed, calls helper shared with GIVE_LOADOUT_TO_PED (0x1419b0140) with collection hash (loadout_default, lo_police_officer) and Hash(\"LoadOut\") across 610 calls. Exact RDR3 community _GIVE_WEAPON_COLLECTION_TO_PED in clean window."
}
```
