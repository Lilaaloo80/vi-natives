---
ns: VEHICLE
aliases: ["_SET_RESERVED_VEHICLE_MODEL_LIMIT"]
confidence: rage.tools estimate low
---
## _SET_RESPAWN_TIME_FOR_VEHICLE_GENERATOR

```c
// 0xADDC96400AE6FA7A
BOOL _SET_RESPAWN_TIME_FOR_VEHICLE_GENERATOR(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A91080",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: (hash, int>=0)->bool. Hash map 14a4a14b8 into pool 1498f1478 (the vehicle-generator pool of the *_VEHICLE_GENERATORS_IN_VOLUME natives), needs flag +0x14 bit0, stores int in per-hash slot 14a4a1478. gamemodes sets 0x7FFFFFFF on delete, 0 near player."
}
```
