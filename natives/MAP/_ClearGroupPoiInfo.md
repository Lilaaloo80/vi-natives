---
ns: MAP
aliases: ["_CLEAR_GPS_POI_ROUTE"]
confidence: rage.tools estimate low
---
## _CLEAR_GROUP_POI_INFO

```c
// 0x24F432657ED52B5A
void _CLEAR_GROUP_POI_INFO(Any p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445CA90",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: under registry lock 147bd78e0 inserts or overwrites a 64-bit key in map 147bd79a8 with the 16 bytes of the struct; 0x29CC erases that key. One shared.cs call. Window ClearGenerated..ClearHalt; noun kept from prior pass, unproven."
}
```
