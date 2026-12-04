---
ns: CAMERA
aliases: ["_REACTIVATE_PED_HEADSHOT_EXECUTE_SLOWCAM"]
confidence: rage.tools r1-medium
---
## _REGISTER_HEADSHOT_EXECUTE_SLOWCAM_PED

```c
// 0x11C1E06D679085AE
void _REGISTER_HEADSHOT_EXECUTE_SLOWCAM_PED(Ped p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CD58A0",
 "calls": 105,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Inserts ped id (+0x9c) with flags (p1,p2) into hash set +0x1790 of local player's +0x10c8 component; _UNFLAG_HEADSHOT_EXECUTE_SLOWCAM_PED removes it. RDR2 community verb REACTIVATE broke RegisterHatedTargetsInArea..RegisterOnAnyDoorEvent; noun kept. [RDR2 same native: _REACTIVATE_PED_HEADSHOT_EXECUTE_SLOWCAM] [RDR2 sam"
}
```
