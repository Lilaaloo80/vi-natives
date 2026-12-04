---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PARACHUTE_AUTO_DEPLOY_HEIGHT_FOR_PLAYER

```c
// 0xBFECBD7BB26944AA
void _SET_PARACHUTE_AUTO_DEPLOY_HEIGHT_FOR_PLAYER(Player p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506E80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: local player ped +0x10C8 object +0x146C = float, next to +0x1460 (0x3AF1) and +0x1464/8 (0xF876); coastguardstealhelis passes 600.0. Window forces SetOf..SetPartial; noun is a guess."
}
```
