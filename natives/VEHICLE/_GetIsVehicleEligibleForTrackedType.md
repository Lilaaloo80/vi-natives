---
ns: VEHICLE
aliases: ["_GET_IS_VEHICLE_MATCHING_DEFINITION", "_GET_IS_VEHICLE_ELIGIBLE_FOR_CONTEXT"]
confidence: rage.tools estimate low
---
## _GET_IS_VEHICLE_ELIGIBLE_FOR_TRACKED_TYPE

```c
// 0x97C581BE878EAE8C
BOOL _GET_IS_VEHICLE_ELIGIBLE_FOR_TRACKED_TYPE(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD22E0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: binary-searches vehicle criteria table 0x1492e2848 (0x90-byte rows): max distance to player, model/class bitmasks, model list, all/any/none tag lists, a condition. Ped twin 0xA161 at the same shared.cs call shape. Noun guessed."
}
```
