---
ns: GRAPHICS
aliases: ["_UPDATE_PALETTE_ON_ENTITY"]
confidence: rage.tools estimate low
---
## _UPDATE_RENDER_TARGET_ON_ENTITY

```c
// 0x8322B5196D98C143
int _UPDATE_RENDER_TARGET_ON_ENTITY(Entity p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C17F90",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: resolves the entity and writes the raw value into its slot through the slot writer _UPDATE_BINK_MOVIE_ON_ENTITY uses, without the bink-handle conversion; returns 1. shared.cs calls (entity,0,v) unless v==-1, as for the bink twin. Follows _UPDATE_BINK_*."
}
```
