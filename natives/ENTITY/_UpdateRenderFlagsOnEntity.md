---
ns: ENTITY
aliases: ["USE_FOOTSTEP_SCRIPT_SWEETENERS"]
confidence: rage.tools estimate low
---
## _UPDATE_RENDER_FLAGS_ON_ENTITY

```c
// 0xAE2EBD5AE0226149
void _UPDATE_RENDER_FLAGS_ON_ENTITY(Entity p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C18300",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: under render lock 147663cc0 finds the entity render slot; if +0x6d&0x40 sets +0x6f bit7=(value!=-1), +0x70=value, then the B385/8322 slot refresh; scripts call (e,0,0) beside _UPDATE_BINK_MOVIE_ON_ENTITY(e,0,-1)"
}
```
