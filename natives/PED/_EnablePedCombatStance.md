---
ns: PED
aliases: ["_ENABLE_PED_COMBAT_BEHAVIOUR_FLAG"]
confidence: rage.tools iter2-medium
---
## _ENABLE_PED_COMBAT_STANCE

```c
// 0xD7E6EB2F7F2ABEB3
void _ENABLE_PED_COMBAT_STANCE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF3850",
 "calls": 202,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped,bool): sets override bit 0x10 at comp 0x47 +0x756 and the bool in bit 0x10 of +0x758; _CLEAR_PED_COMBAT_STANCE clears the same override bit; scripts save/restore it with combat attributes 28/61; sorts after _DOES_PED_HAVE_COMBAT_STANCE"
}
```
