---
ns: POPULATION
aliases: ["_SET_VEHICLE_POOL_RESET_ENABLED", "_SET_TRACKING_SLOT_TABLE_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_USE_GENERATED_POPULATION_CLEARS

```c
// 0x37108DFD10146EFA
void _SET_USE_GENERATED_POPULATION_CLEARS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04508F00",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: true numbers the 40 zone groups (14a172c50, 0x490 each) once and sets flag 14a17f9d0; false releases every active group and zeroes the count. Only 0xFD5D/0x0FA7/0x8C39/0xBA58 touch that pool. Heist scripts toggle it. SetTime..SetVehicle."
}
```
