---
ns: VEHICLE
aliases: ["_EQUIP_VEHICLE_SETUP_REPLACE"]
confidence: rage.tools iter2-medium
---
## _EQUIP_VEHICLE_SETUP_IF_VALID

```c
// 0x0C9944B00BBAAA5B
BOOL _EQUIP_VEHICLE_SETUP_IF_VALID(Vehicle p0, int p1, int p2, BOOL p3);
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
 "rva": "0x04A81510",
 "calls": 5,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "As _EQUIP_VEHICLE_SETUP_FORCED but applies list 0x14a4b9c30 entry only when its validity check passes; always releases the baked setup (pool 0x14a4a03c8); returns 1 when the vehicle resolves. Sorts after ..._FORCED, before EXPLODE_PROJECTILES."
}
```
