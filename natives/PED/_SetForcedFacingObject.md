---
ns: PED
aliases: ["_SET_GAME_OBJECT_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_FORCED_FACING_OBJECT

```c
// 0x1782B2A3176DB5F1
void _SET_FORCED_FACING_OBJECT(Ped p0, Object p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F920",
 "calls": 37,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: same component: stores the object's pool handle at +0x418 (ResolveObjectRef), unregisters the old object and resets target slots; scripts clear it with a null object; third of the angle/coords/object trio, window SetForceVehicle..SetHeli"
}
```
