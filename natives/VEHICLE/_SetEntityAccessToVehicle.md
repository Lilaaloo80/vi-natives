---
ns: VEHICLE
confidence: rage.tools iter1-medium
---
## _SET_ENTITY_ACCESS_TO_VEHICLE

```c
// 0xCCCFF4730001EA4B
void _SET_ENTITY_ACCESS_TO_VEHICLE(Vehicle p0, Entity p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A8C180",
 "calls": 496,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x04A8C180->0x04aa5da0: CVehicle+CEntity, ensures comp 0x3000a (with _SET_AUTHORIZED_VEHICLE_ACCESS_FLAGS, 566x co-occur), adds/updates {entity,state,prio=2} at +0x20 (496 calls; 1/2/6/8/10). Window REQUEST_WEAPON_HIGH_DETAIL_MODEL..SET_PED_DROPS_INVENTORY_WEAPON."
}
```
