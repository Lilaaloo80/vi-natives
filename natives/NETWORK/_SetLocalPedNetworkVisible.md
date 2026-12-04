---
ns: NETWORK
aliases: ["SET_DISABLE_TURRET_MOVEMENT"]
confidence: rage.tools r1-stub
---
## _SET_LOCAL_PED_NETWORK_VISIBLE

```c
// 0x0A928622DD3031B6
void _SET_LOCAL_PED_NETWORK_VISIBLE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C16E00",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Demoted official: empty stub handler. One call, (ped, 0) on the original ped in avatar mode just before its clone is shown; no vehicle/turret. GTA V SET_DISABLE_TURRET_MOVEMENT takes (vehicle,int). Name is a guess fitting SetItem..<x<SetLocalPlayer."
}
```
