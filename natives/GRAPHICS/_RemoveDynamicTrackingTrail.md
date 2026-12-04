---
ns: GRAPHICS
aliases: ["_REMOVE_DYNAMIC_DECAL"]
confidence: rage.tools estimate low
---
## _REMOVE_DYNAMIC_TRACKING_TRAIL

```c
// 0x10487757FAA18802
void _REMOVE_DYNAMIC_TRACKING_TRAIL(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C10DE0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: binary-searches the 0xa0-byte records of store 0x1492aefa0 by id (the store 0xD048 fills) and clears the attach flag +0x69 and entity +0x6c (0x1ffff); wheelchairescape calls it per id after STOP_PARTICLE_FX_LOOPED. Twin of _CREATE_DYNAMIC_TRACKING_TRAIL."
}
```
