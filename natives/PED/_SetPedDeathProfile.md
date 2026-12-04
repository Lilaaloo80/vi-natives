---
ns: PED
confidence: rage.tools estimate low
---
## _SET_PED_DEATH_PROFILE

```c
// 0x762C1D88D60CAC6E
void _SET_PED_DEATH_PROFILE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD8830",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: stores the hash at +0x528 of ped injury comp 0x15 (made if missing) when 0 or found in a 0xd8-byte record table; introprologue passes Hash(\"player\") and 0x683AE888 with _SET_TOTAL_PED_DAMAGE_FROM_AI. Sorts _SET_PED_DAMAGE_RULE < x < SET_PED_DENSITY_*."
}
```
