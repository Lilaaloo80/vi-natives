---
ns: VEHICLE
aliases: ["GET_NPC_IS_ACTIVE"]
confidence: rage.tools estimate low
---
## _GET_MODEL_LENGTH_CLASS

```c
// 0xE3E90628DBA65261
int _GET_MODEL_LENGTH_CLASS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445E3B0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: model info 1400bf810; only vehicle models of vehicle type 9: bbox max.y-min.y (+0x44/+0x34) against two estate thresholds 147bd5b40/44 gives 3/2/1, else 0. native.cs wraps it beside _IS_LARGE_VEHICLE_MODEL_PRIMARY"
}
```
