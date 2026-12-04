---
ns: WATER
confidence: rage.tools estimate low
---
## _SET_WATER_GRID_CENTRE_ENTITY

```c
// 0x0FFFD09603F21411
void _SET_WATER_GRID_CENTRE_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A95320",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: resolves the entity and stores it with mode 2 for the same grid-centre reader 140844af0 (mode 4 = 0x0FFFC coords, mode 1 = _RESET_WATER_GRID_CENTRE camera). Sibling of 0x0FFFC; subsystem noun shared with the family."
}
```
