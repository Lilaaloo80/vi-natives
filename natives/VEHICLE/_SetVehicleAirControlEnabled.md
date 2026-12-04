---
ns: VEHICLE
aliases: ["SET_VEHICLE_ACTIVE_DURING_PLAYBACK"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_AIR_CONTROL_ENABLED

```c
// 0xCEE10C4718B0D4AD
void _SET_VEHICLE_AIR_CONTROL_ENABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91AE0",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: control comp (SharedBy44, as landing-gear and control-input natives) byte +0x14d = bool; one program sets 1 when resetting player driving state. Window SetVehicleAi.. < X < _SET_VEHICLE_ALARM_TIME; noun guessed."
}
```
