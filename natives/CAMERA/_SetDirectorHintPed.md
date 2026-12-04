---
ns: CAMERA
confidence: rage.tools iter2-medium
---
## _SET_DIRECTOR_HINT_PED

```c
// 0x86627FEF930149FE
void _SET_DIRECTOR_HINT_PED(int p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD6BB0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Gameplay camera director (145073c10): u16 mode at +0xbfc, ped ref at +0xc08 swapped, changed flag +0xc2a; scripts call (0,null) when IS_GAMEPLAY_HINT_ACTIVE and (mode,ped) for a nearby same-interior entity. Window SET_COMBAT_FLOAT..SET_FAR_DRAW_VEHICLES."
}
```
