---
ns: PED
aliases: ["_SET_PED_MENTAL_STATE"]
confidence: rage.tools iter1-medium
---
## _SET_PED_MIN_INJURY_LEVEL

```c
// 0xD4284D0DB6C62766
void _SET_PED_MIN_INJURY_LEVEL(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD9FB0",
 "calls": 258,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BD9FB0->0x04BE0510 sets injury/incap comp 0x15 +0x20->+0xB4 (0..6, default 6, >=+0xB0) and refreshes part flags; pairs with _SET_PED_MAX_INJURY_LEVEL (+0xB0) & _RESET_PED_INJURY_STATE; sorts before SET_PED_MIN_MOVE_BLEND_RATIO; allies pass 1 beside incapacitation."
}
```
