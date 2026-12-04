---
ns: ENTITY
aliases: ["_SET_ENTITY_LERP_FINISHED"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_KINEMATIC_TO_DYNAMIC

```c
// 0x470123D0D1D2BAAB
void _SET_ENTITY_KINEMATIC_TO_DYNAMIC(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C14520",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: gets the kinematic-target comp (byte 0x40d, set by _SET_ENTITY_KINEMATIC_TARGET) and, when removable, calls its manager vtable +0x10 to drop it. Only call follows SET_ENTITY_DYNAMIC(veh,1). Must sort after KINEMATIC_TARGET, before SET_ENTITY_LIGHTS."
}
```
