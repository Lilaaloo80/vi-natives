---
ns: WEAPON
confidence: rage.tools iter2-medium
---
## _LOWER_PED_WEAPON

```c
// 0x95FBCAB45144FE29
void _LOWER_PED_WEAPON(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C1160",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Ped task tree +0x650: clears aim bit 0x80 (+0x610/+0x608), resets target's task 0x157 and its combat-component entry for this ped, zeroes target handle +0x50c; atmmugging calls it when the ped _IS_PED_AIMING. Window LaunchPedAction..MakeObjectNotCarriable"
}
```
