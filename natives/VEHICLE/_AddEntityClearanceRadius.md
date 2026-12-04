---
ns: VEHICLE
aliases: ["SET_SPECIAL_FLIGHT_MODE_RATIO"]
confidence: rage.tools iter2-medium
---
## _ADD_ENTITY_CLEARANCE_RADIUS

```c
// 0x097595D7B800F25D
void _ADD_ENTITY_CLEARANCE_RADIUS(Entity p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7E2B0",
 "calls": 42,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(entity, float>=0) inserts/updates id->float in global table 14a4b9bf8 that _REMOVE_ENTITY_CLEARANCE_RADIUS deletes from (co-called 11x); scripts pass 2.3..60 for the vehicle a ped uses. ADD/REMOVE twin"
}
```
