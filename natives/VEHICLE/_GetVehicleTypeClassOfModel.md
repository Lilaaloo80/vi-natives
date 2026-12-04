---
ns: VEHICLE
aliases: ["HAS_ASSET_LOADED"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_TYPE_CLASS_OF_MODEL

```c
// 0x0D47F8294BEF4CB2
int _GET_VEHICLE_TYPE_CLASS_OF_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445F6E0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: model info 1400bf810 (type 5 vehicle) type +0x1dc: 0/2/7/8 -> 1, 9/10/11 -> 4, else 0 (142b22b90). native.cs wraps it beside _GET_MODEL_LENGTH_CLASS/_IS_LARGE_VEHICLE_MODEL_*. Class meaning guessed; window GetVehicleNodeType..Give."
}
```
