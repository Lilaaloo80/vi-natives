---
ns: PED
confidence: rage.tools estimate low
---
## _SET_PED_AI_FLAGS

```c
// 0x8D4C9CA7B13B15D0
void _SET_PED_AI_FLAGS(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD7940",
 "calls": 77,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ORs int into byte +0x1bd5 of the ped combat component (SET_COMBAT_FLOAT's); bit 4 skips a range test near +0x16c0. Scripts pass 1/2/4 right after SET_PED_DEFENSIVE_AREA_VOLUME. Window forces SetPedAccuracy..SetPedCombatAbility."
}
```
