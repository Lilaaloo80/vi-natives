---
ns: VEHICLE
aliases: ["_GET_IS_FRONT_BUMPER_DAMAGED", "_GET_IS_LEFT_VEHICLE_HEADLIGHT_DAMAGED"]
confidence: rage.tools iter1-official
---
## GET_IS_LEFT_VEHICLE_HEADLIGHT_DAMAGED

```c
// 0x91C3DD274DB23C2B
BOOL GET_IS_LEFT_VEHICLE_HEADLIGHT_DAMAGED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A838A0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A838A0 (impl 0x04ab1ae0): official GTA V VEHICLE name (2/1); damage comp 0x144db7b80 queries part type 0x6897f5c3 matching model bone +0x106 (L twin of 0xBC956B2B +0x108); OR'd w/ IS_VEHICLE_DOOR_DAMAGED in bulletproofdemonstration/separatedcouple; clean L<R order."
}
```
