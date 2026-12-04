---
ns: VEHICLE
aliases: ["_GET_ENTITY_ATTACHED_TO_ANY_HOOK", "_GET_ENTITY_ATTACHED_TO_CARGOBOB"]
confidence: rage.tools iter1-official
---
## GET_ENTITY_ATTACHED_TO_CARGOBOB

```c
// 0x6F01E9E1DD20E629
Entity GET_ENTITY_ATTACHED_TO_CARGOBOB(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A82F40",
 "calls": 16,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "0x04A82F40 (impl 0x05e8c060): official GTA V VEHICLE name; exact depth-2 call graph of GET_VEHICLE_ATTACHED_TO_CARGOBOB (ResolveVehicleRef, 0x144dc40b0 hook list +0xd8/+0x1c8, 0x141fbbac0 Entity handle) w/o tow-truck guard; precedes GET_ENTITY_ATTACHED_TO_TOW_TRUCK (2/2)."
}
```
