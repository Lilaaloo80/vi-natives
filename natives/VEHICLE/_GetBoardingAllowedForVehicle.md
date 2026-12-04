---
ns: VEHICLE
aliases: ["_GET_CAN_VEHICLE_ENGINE_START"]
confidence: rage.tools estimate low
---
## _GET_BOARDING_ALLOWED_FOR_VEHICLE

```c
// 0x0CB72C05680C2188
BOOL _GET_BOARDING_ALLOWED_FOR_VEHICLE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A82310",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: vehicle with physics component flag bit 4, speed^2 < 100 (under 10 m/s) and entity float +0x68 > 0 -> true; gamemodes gates two vehicle menu options on it; window GET_BLOCKING_STATE_IS_IDLE..GET_BOXCAR_MODEL; noun guessed"
}
```
