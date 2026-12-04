---
ns: WATER
aliases: ["_RESET_WATER_SIMULATION_FOCUS"]
confidence: rage.tools iter2-medium
---
## _RESET_WATER_GRID_CENTRE

```c
// 0x0FFFB09603F21411
void _RESET_WATER_GRID_CENTRE();
```

## Research
```json
{
 "rva": "0x04A8D9C0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "(): sets the grid-centre mode global to 1 (follow the gameplay camera) and clears the entity global; siblings 0x0FFFC (_SET_WATER_GRID_CENTRE_COORDS, mode 4) and 0x0FFFD (_SET_WATER_GRID_CENTRE_ENTITY, mode 2). Called beside _CLEAR_WATER_EFFECT_AREAS."
}
```
