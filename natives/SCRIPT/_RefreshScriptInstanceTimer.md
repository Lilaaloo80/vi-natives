---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _REFRESH_SCRIPT_INSTANCE_TIMER

```c
// 0xC602C2023F669712
void _REFRESH_SCRIPT_INSTANCE_TIMER(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8CAA0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: validates handle in instance pool DAT_14a922ec8 and sets record +0x28 = bool ? 0 : current time; story000 passes 'far away or sphere not visible' each frame. Between _REFILL_AMMO_IN_CURRENT_PED_WEAPON and _REGISTER_VEHICLE_AI_FLAG."
}
```
