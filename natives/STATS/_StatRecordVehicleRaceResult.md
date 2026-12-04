---
ns: STATS
aliases: ["_STAT_VEHICLE_RACE_RESULT", "_STAT_RECORD_VEHICLE_RACE_EVENT"]
confidence: rage.tools estimate low
---
## _STAT_RECORD_VEHICLE_RACE_RESULT

```c
// 0xE62D59A309DD7787
void _STAT_RECORD_VEHICLE_RACE_RESULT(Hash p0, int p1, BOOL p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04464740",
 "calls": 4,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: 14447bfa0 classes the local player's vehicle (class byte, model tags 'muscle' etc. -> 4/6/7, default 0x1E) and posts it with the args; vehicleracing switches race type to a hash and passes Method_2()==0 as won flag; sorts after table-game rows"
}
```
