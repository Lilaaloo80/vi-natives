---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CAN_USE_EMERGENCY_LIGHTS"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_CAN_OPERATE_LIGHTS

```c
// 0x1AE2DB228675D0A9
void _SET_VEHICLE_CAN_OPERATE_LIGHTS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A924B0",
 "calls": 15,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: lights/siren comp (SharedBy31) byte +0x63 bit6 = bool, no refresh (lights-forced-off writes +0x63 bit1 and refreshes). billionairewheelchairescape sets 1 then 0 on one vehicle. Sorts CanLeakPetrol..CanPullOver."
}
```
