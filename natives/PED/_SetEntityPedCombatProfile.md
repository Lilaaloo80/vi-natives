---
ns: PED
aliases: ["_SET_ENTITY_TARGETING_PROFILE"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_PED_COMBAT_PROFILE

```c
// 0x1484A0E459DAA87E
void _SET_ENTITY_PED_COMBAT_PROFILE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD7330",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: hash to +0x1828 of combat info (accuracy profile +0x1808, targeting profile +0x180c). clubtowerblock uses it instead of _SET_PED_ACCURACY_PROFILE on escalation. Exec window forces SetEntity[F..U]; noun guessed."
}
```
