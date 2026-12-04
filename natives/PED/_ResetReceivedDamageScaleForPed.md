---
ns: PED
confidence: rage.tools iter1-medium
---
## _RESET_RECEIVED_DAMAGE_SCALE_FOR_PED

```c
// 0x76C62781469099DD
void _RESET_RECEIVED_DAMAGE_SCALE_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD5410",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BD5410->FUN_144be4290 writes 1.0f (0x3f800000) to +0x20 of ped damage-modifier record (SharedBy17_GetTotalPedDamageFromAi), undoing 0xF14EF1058EFF53D6 (dirtracerfinale setup/teardown, airportheistfinale). Not RESET_PED_VISIBLE_DAMAGE."
}
```
