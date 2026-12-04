---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_BEACHED_BOAT_SPEED_SCALE

```c
// 0xBDCF7852670F10D8
void _SET_BEACHED_BOAT_SPEED_SCALE(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8E4A0",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: boat comp (SharedBy40, as _IS_BOAT_GROUNDED) float +0x6a8 = clamp(v,0.1,1). lifeguardtower sets 0.1 while _IS_BOAT_GROUNDED, 1.0 once afloat. Window forces SetB[a-h]: SetAutopilotActive < SetBeached < SetBikeEasyToLand."
}
```
