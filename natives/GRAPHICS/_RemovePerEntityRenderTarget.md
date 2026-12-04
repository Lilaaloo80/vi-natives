---
ns: GRAPHICS
aliases: ["_REMOVE_RENDER_TARGET_FROM_ENTITY"]
confidence: rage.tools estimate low
---
## _REMOVE_PER_ENTITY_RENDER_TARGET

```c
// 0x6CEAB8DEDA79634D
void _REMOVE_PER_ENTITY_RENDER_TARGET(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11520",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: under lock 0x147663cc0 finds the entity's own render-target slot (keyed by entity handle, after the model lookup) and clears it. RemoveRender sorted after next _REMOVE_PREFETCH_AREA; renamed to fit RemoveParticleFx<x<RemovePrefetch."
}
```
