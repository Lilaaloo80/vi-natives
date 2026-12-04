---
ns: AUDIO
aliases: ["_QUEUE_LAW_REPORT_WITNESS_AT_COORD"]
confidence: rage.tools estimate low
---
## _QUEUE_LAW_REPORT_WITNESS_AT_COORDS

```c
// 0xF625BBF071B1E61D
BOOL _QUEUE_LAW_REPORT_WITNESS_AT_COORDS(Ped p0, Vector3 p1, Hash p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04BF7950",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: same args as 0xD9C0 but one report builder for levels 1..6 (level 6 adds a ped state flag); crime hashes crime_assault/crime_bank_robbery with the player's coords; robbergetawaydriver retries until true; > _VEHICLE_ON_STREET"
}
```
