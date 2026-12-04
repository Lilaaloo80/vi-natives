---
ns: PAD
aliases: ["_DEACTIVATE_CONTROL_ACTION", "_DELETE_CONTROL_ACTION_STATE"]
confidence: rage.tools estimate low
---
## _DEACTIVATE_CONTROL_TOGGLE

```c
// 0x4ED9C8D299271553
void _DEACTIVATE_CONTROL_TOGGLE(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BC91E0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: (control, action) on pad manager +0x2C0; acts on the bound mapping only when its flag bit 2 is set (FUN_1414f3780(...,1)); gamemodes calls it on INPUT_ATTACK/INPUT_VEH_CAR_ATTACK when fire is barred. Between 0xB02B and _DEBOUNCE_CONTROL_ACTION"
}
```
