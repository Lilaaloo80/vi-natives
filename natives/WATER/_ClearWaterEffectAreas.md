---
ns: WATER
confidence: rage.tools estimate low
---
## _CLEAR_WATER_EFFECT_AREAS

```c
// 0x0FFFA09603F21411
void _CLEAR_WATER_EFFECT_AREAS();
```

## Research
```json
{
 "rva": "0x04A7FE50",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: resets two global water records (0x14a509240, 0x14a7299a0: flag=1, +0x88/+0x108 counts=0). Hash family 0x0FFF{A,B,C,D}09603F21411 with _RESET_WATER_GRID_CENTRE; discoverables calls it on reservoir terminal cleanup."
}
```
