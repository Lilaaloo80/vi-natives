---
ns: WEAPON
aliases: ["SET_PED_DROPS_WEAPON"]
confidence: rage.tools estimate low
---
## _SET_PED_DEFAULT_WEAPON_STATE

```c
// 0x2D1DB6A23A7663B3
void _SET_PED_DEFAULT_WEAPON_STATE(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A90A80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ped weapon comp (slot 0x4b, shared w/ 0x74A4/0xA3F3) +0x1600={0.0f,0.5f}, clears +0x1630 bit1; no drop/pickup code. GTA V hash absent; RDR2 twin 0xC589 sorts before SET_PED_DROPS_INVENTORY_WEAPON. Demoted."
}
```
