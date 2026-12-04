---
ns: MAP
aliases: ["_CLEAR_GPS_ROUTE_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _CLEAR_GROUP_POI_STATE

```c
// 0xC2195EB4C8D8B319
void _CLEAR_GROUP_POI_STATE(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445CAE0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: inserts or overwrites the 32-bit id in map 147bdb968 with the referenced int; 0x2556 erases the id. shared.cs passes a state hash then tests interacting/exhausted/blocked and p1.f_50 bit 32. Noun unproven."
}
```
