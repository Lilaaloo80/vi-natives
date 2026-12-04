---
ns: ENTITY
confidence: rage.tools estimate low
---
## _UPDATE_VISUAL_STATE_ON_ENTITY

```c
// 0xC98DB4FF5D1D01DF
void _UPDATE_VISUAL_STATE_ON_ENTITY(Entity p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C18410",
 "calls": 106,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: entity key in render maps 0x147661238/228 under lock 147663cc0, allocates an entity render-target record from the 400-slot pool and stores a 64-bit hash; screens/cellphone then _SET_ENTITY_LIGHTS_ENABLED. ScriptedSpotLight<NAME<UseParticleFxAsset"
}
```
