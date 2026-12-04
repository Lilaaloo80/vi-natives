---
ns: VEHICLE
aliases: ["_GET_REGISTERED_VEHICLE_HASH"]
confidence: rage.tools estimate low
---
## _GET_PREDEFINED_VEHICLE_HASH

```c
// 0x30781299D6C7DCAA
Hash _GET_PREDEFINED_VEHICLE_HASH(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A85680",
 "calls": 46,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: hash at +0x140 of vehicle comp 144db6340; with false returns 0 when inventory comp +0x4e9 bit 1 is set. Scripts check GET_ENTITY_MODEL then compare to fixed hashes, or store it in a decorator. Noun guessed; window Possible<x<PredefinedWeapon."
}
```
