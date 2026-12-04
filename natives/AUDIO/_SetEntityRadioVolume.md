---
ns: AUDIO
aliases: ["SET_GRASS_CULL_SPHERE"]
confidence: rage.tools r1-medium
---
## _SET_ENTITY_RADIO_VOLUME

```c
// 0x3ABE57D595F9AD3F
BOOL _SET_ENTITY_RADIO_VOLUME(Entity p0, float p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BF8A10",
 "calls": 33,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Demoted SET_GRASS_CULL_SPHERE: disasm takes (entity,float,bool)->BOOL, resolves the entity, builds msg 8, clamps float to 0..1 and applies via 140177340/14246fe80, as C7AD ambient emitter radio volume. Fits SET_ENTITY_FOR_NULL..SET_HORN."
}
```
