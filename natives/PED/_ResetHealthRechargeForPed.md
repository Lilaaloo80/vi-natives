---
ns: PED
aliases: ["_RESET_PED_BLEEDING"]
confidence: rage.tools iter1-high
---
## _RESET_HEALTH_RECHARGE_FOR_PED

```c
// 0x17E214FB5D7EA2AD
void _RESET_HEALTH_RECHARGE_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD4C70",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BD4C70->FUN_144be44f0 clears comp 0x15 +0x17 bit 1 and recomputes +0x89 via FUN_140b44ea0 (shared only with _DISABLE_PED_HEALTH_RECHARGE and _RESET_PLAYER_HEALTH_RECHARGE, line-for-line Ped twin of the latter). Sorts between ResetE..ResetPedB."
}
```
