---
ns: ENTITY
aliases: ["_REMOVE_PAIRED_ENTITIES_FROM_VEHICLE"]
confidence: rage.tools estimate low
---
## _REMOVE_PARTICLE_FX_FROM_OWNERS

```c
// 0x2A7A3A72438480BB
BOOL _REMOVE_PARTICLE_FX_FROM_OWNERS(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C113B0",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: vehicles only (type byte 2): walks owner-comp entries (0x30 bytes, flag +0x25 bit 2) and releases each, returns TRUE; scripts call it right before _SET_ENTITY_OWNER on the same vehicle. Name forced by the official ptfx window."
}
```
