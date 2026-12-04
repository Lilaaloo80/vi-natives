---
ns: VEHICLE
aliases: ["SET_VEHICLE_ACT_AS_IF_HIGH_SPEED_FOR_FRAG_SMASHING", "_SET_VEHICLE_AI_DRIVER_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_AI_FORCE_FRAG_SMASHING

```c
// 0x17DF6BE4854EEE0A
void _SET_VEHICLE_AI_FORCE_FRAG_SMASHING(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91A80",
 "calls": 25,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: comp 144db7a10 dword +0x228 bit0 = bool; antiquechase/motelambulance set 1 on the chase vehicle around SET_FORCE_OBJECT_THIS_FRAME. GTA V's frag-smashing setter sorts outside; window forces SetVehicleAi[A-z] < SetVehicleAir."
}
```
