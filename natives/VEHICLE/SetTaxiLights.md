---
ns: VEHICLE
aliases: ["_SET_TRAFFIC_LIGHT_STATE_FOR_VEHICLE", "_SET_TAXI_LIGHTS"]
confidence: rage.tools iter1-official
---
## SET_TAXI_LIGHTS

```c
// 0x79C3A6DD968D5E7B
void SET_TAXI_LIGHTS(Vehicle p0, BOOL state);
```

## Parameters
* **p0**:
* **state**:

## Research
```json
{
 "rva": "0x04A91550",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A91550 (3/0): resolves Vehicle, gates type < 7 (automobile/plane), sets descriptor 0x1466cea00 on lights comp 0x144e9dbe0 via 0x14006be10 (SET_VEHICLE_FULLBEAM path). Matches GTA5 VEHICLE::SET_TAXI_LIGHTS (3/0), just before SET_TRAILER_LEGS_RAISED; planesmuggling."
}
```
