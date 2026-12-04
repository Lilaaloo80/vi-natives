---
ns: VEHICLE
aliases: ["_GET_IS_REAR_BUMPER_DAMAGED", "_GET_IS_RIGHT_VEHICLE_HEADLIGHT_DAMAGED"]
confidence: rage.tools iter1-official
---
## GET_IS_RIGHT_VEHICLE_HEADLIGHT_DAMAGED

```c
// 0xBC956B2BF73179A5
BOOL GET_IS_RIGHT_VEHICLE_HEADLIGHT_DAMAGED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83900",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A83900 (impl 0x04ab1950): official GTA V VEHICLE name (2/1); identical twin of 0x91C3DD27 checking model bone short +0x108 instead of +0x106 for part type 0x6897f5c3 damage; OR'd w/ LEFT & IS_VEHICLE_DOOR_DAMAGED in bulletproofdemonstration/separatedcouple; clean window."
}
```
