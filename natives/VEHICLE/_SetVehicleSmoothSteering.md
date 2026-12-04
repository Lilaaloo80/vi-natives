---
ns: VEHICLE
aliases: ["_SET_VEHICLE_SMOOTH_STOP"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_SMOOTH_STEERING

```c
// 0x8604DA1A956F997C
void _SET_VEHICLE_SMOOTH_STEERING(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A94720",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: driver flags comp 0x30011 +0x14 bit 28, flag id 0x3c; set 1 on race/chase vehicles with SET_VEHICLE_IS_RACING, SET_DISABLE_SUPERDUMMY, _SET_SCRIPTED_VEHICLE_DRIVER_FLAG(0). Noun guessed; sorts after 0x93B1."
}
```
