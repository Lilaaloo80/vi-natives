---
ns: VEHICLE
aliases: ["SET_VEH_HAS_NORMAL_RADIO", "_SET_VEHICLE_HAS_SIREN_LIGHTS_RESET", "_SET_VEHICLE_HAS_NO_SIREN_AUDIO"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_HAS_OVERRIDDEN_LIGHTS

```c
// 0xF407B85AD006F6F0
void _SET_VEHICLE_HAS_OVERRIDDEN_LIGHTS(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A93660",
 "calls": 28,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: one-shot, lights comp byte +0x61 |= 2 (+0x61 feeds the headlight state code); called right before three _SET_LIGHTS_STATE calls and SET_VEHICLE_LIGHTS on scripted vehicles. Window HasMutedSirens < HasO < HasStrongAxles."
}
```
