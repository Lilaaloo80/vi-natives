---
ns: PED
aliases: ["_GET_CURRENTLY_CARRIED_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_CURRENTLY_HELD_ENTITY

```c
// 0x4B9A8E71926063E3
Entity _GET_CURRENTLY_HELD_ENTITY(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A82A20",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "140a319b0(ped,1,0) returns the held weapon object, else the object the ped item comp references (+0x3fc), as a handle (0 when none); scripts test DOES_ENTITY_EXIST and two prop models. Sorts _GET_CURRENT_VEHICLE_ITEM < x < _GET_DEFAULT_AMMO_ITEM_FOR_WEAPON."
}
```
