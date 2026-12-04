---
ns: LAW
confidence: rage.tools iter1-medium
---
## _SET_ALL_PEDS_IGNORE_PED_CRIMES

```c
// 0xC1633965659D7DBA
void _SET_ALL_PEDS_IGNORE_PED_CRIMES(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E8FEF0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03E8FEF0->0x03E96EE0 resolves ped (2 cells) and sets bit 27 of ped law component +0x10 flags. shared.cs toggles on GET_PLAYER_PED beside 0xCC94A82A03884C23 & SET_PED_CONFIG_FLAG 948. Not SET_ALL_NEUTRAL_RANDOM_PEDS_FLEE. Window SET_ALL_NEUTRAL..SET_ALL_RANDOM_PEDS_FLEE_*"
}
```
