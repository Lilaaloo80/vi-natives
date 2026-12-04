---
ns: PED
confidence: rage.tools estimate low
---
## _SET_PED_FORCE_AIM

```c
// 0x5B0D5C1759968CEC
void _SET_PED_FORCE_AIM(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD8DE0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes bit 9 of +0x174 in ped component 0x2C; scripts set 1 with HIDE_PED_WEAPON_FOR_SCRIPTED_CUTSCENE(false)/SET_PLAYER_FORCED_AIM and before TASK_COMBAT_HATED_TARGETS; window SetPedFlee..SetPedGameplayFlag"
}
```
