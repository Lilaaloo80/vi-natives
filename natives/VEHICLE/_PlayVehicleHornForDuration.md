---
ns: VEHICLE
aliases: ["_SET_VEHICLE_HORN_FOR_DURATION"]
confidence: rage.tools iter1-high
---
## _PLAY_VEHICLE_HORN_FOR_DURATION

```c
// 0x73018455AC002583
void _PLAY_VEHICLE_HORN_FOR_DURATION(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C540",
 "calls": 41,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C540(impl 0x4aa5940) stops horn (SharedBy7_StopVehicleHorn) then dispatches HORN event 0x3E34681F for durationMs*0.001s (-1=1e8s); scripts pass 1000/1500/2500ms. Restores _PLAY_ verb from forced _SET_ in true O..P band (PedDrops..RaiseConvertibleRoof)."
}
```
