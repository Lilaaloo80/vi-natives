---
ns: ENTITY
aliases: ["_REMOVE_OWNERSHIP_OF_ENTITY"]
confidence: rage.tools estimate low
---
## _REMOVE_PARTICLE_FX_FROM_OWNED_ENTITY

```c
// 0x8C2E59018695AB61
int _REMOVE_PARTICLE_FX_FROM_OWNED_ENTITY(Entity p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C11320",
 "calls": 18,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: when flags != 0 edits the entity's owner-pair records (helper shared with _SET_ENTITY_OWNER), always returns 0; scripts pass (vehicle,2,1) and (ped/weapon/prop,64,1). Behaviour is ownership; name only fits the official ptfx window."
}
```
