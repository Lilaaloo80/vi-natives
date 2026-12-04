---
ns: PED
aliases: ["_SET_OVERRIDE_PED_BLOOD_FLAGS", "_SET_PED_ACCEPTS_DAMAGE_OVERLAYS"]
confidence: rage.tools iter2-medium
---
## _SET_OVERRIDE_PED_DAMAGE_EFFECTS

```c
// 0xCB20DACD0159ED93
void _SET_OVERRIDE_PED_DAMAGE_EFFECTS(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD7650",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Damage set +0x1408 disable mask: true clears bits 0xE, false sets them; siblings 2BDC (_SET_OVERRIDE_PED_DAMAGE_PACKS, bit 4) and blood pools (0xA), so this covers both. getaway script toggles 1/0 on a perschar. Window <OVERRIDE_PED_DAMAGE_PACKS."
}
```
