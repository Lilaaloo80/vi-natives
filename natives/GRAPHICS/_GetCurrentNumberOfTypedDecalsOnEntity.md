---
ns: GRAPHICS
aliases: ["_GET_CURRENT_NUMBER_OF_TRACKED_SOURCES_ON_ENTITY"]
confidence: rage.tools estimate low
---
## _GET_CURRENT_NUMBER_OF_TYPED_DECALS_ON_ENTITY

```c
// 0x4382DFD9B5266CA6
int _GET_CURRENT_NUMBER_OF_TYPED_DECALS_ON_ENTITY(Entity p0, Hash p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C09410",
 "calls": 8,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: counts records of the decal store 0x14a226be4 (shared with _DOES_VEHICLE_HAVE_DAMAGE_DECALS) owned by the entity, matching the type hash (0 = any) and float +0xd4 >= arg. Scripts count four types on a tagged vehicle. Entity twin of 0x5A1D, sorts after it."
}
```
