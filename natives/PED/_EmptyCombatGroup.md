---
ns: PED
confidence: rage.tools iter1-high
---
## _EMPTY_COMBAT_GROUP

```c
// 0xCCD4E15ECC8E3A8D
void _EMPTY_COMBAT_GROUP(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD0370",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03CD0370->143ce3b00 finds combat group in 0x149e40c58 and walks list +0xd8 calling FUN_141511bd0(member,0xb)->FUN_141511c00 (shared with _CLEAR_PED_COMBAT_GROUP). Called in billionaireprecinctassault.cs before removing group 0xACB7; sits before _EVALUATE_EASING_CURVE_LERP."
}
```
