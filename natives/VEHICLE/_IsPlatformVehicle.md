---
ns: VEHICLE
aliases: ["_IS_PLAYER_VEHICLE_MODEL_RESTRICTED"]
confidence: rage.tools iter2-medium
---
## _IS_PLATFORM_VEHICLE

```c
// 0x5410392A22E7E34D
BOOL _IS_PLATFORM_VEHICLE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF6640",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Model-info predicate 144fc6490 (shared with _IS_PED_USING_VEHICLE_RIDE_POINT, _PROTECT_VEHICLE_PLATFORM_STATE) or model flag +0x41a bit 6; scripts treat it like 'riders fit even with no seats' beside GET_VEHICLE_MAX_NUMBER_OF_PASSENGERS."
}
```
