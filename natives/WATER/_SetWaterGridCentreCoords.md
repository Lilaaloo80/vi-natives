---
ns: WATER
confidence: rage.tools estimate low
---
## _SET_WATER_GRID_CENTRE_COORDS

```c
// 0x0FFFC09603F21411
void _SET_WATER_GRID_CENTRE_COORDS(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A952C0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: sets mode 4 and a packed 2D point read by 140844af0, which grid-snaps a centre that otherwise follows the camera (mode 1, _RESET_WATER_GRID_CENTRE) or an entity (mode 2, 0x0FFFD). Hash family 0x0FFFA-D; WATER noun from reservoir use."
}
```
