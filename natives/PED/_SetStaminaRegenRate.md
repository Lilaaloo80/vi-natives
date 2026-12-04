---
ns: PED
aliases: ["SET_SCRIPTED_ANIM_SEAT_OFFSET", "_SET_STAMINA_VALUE", "_SET_PED_STAMINA_CHANGE_RATE"]
confidence: rage.tools iter1-medium
---
## _SET_STAMINA_REGEN_RATE

```c
// 0xD9020AF1FD9C13AF
void _SET_STAMINA_REGEN_RATE(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDB910",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDB910->0x04BDF400 writes float to stamina comp +0x98 (shared with _GET_PED_STAMINA/CHANGE_PED_STAMINA); called with -1*_GET_PED_MAX_STAMINA beside _SET_STAMINA_RECHARGE_MULTIPLIER(0) and with 0 in clubstealcar.cs; sorts right after _SET_STAMINA_RECHARGE_MULTIPLIER."
}
```
