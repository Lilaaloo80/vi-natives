---
ns: TASK
confidence: rage.tools iter1-high
---
## _CLEAR_PED_DESIRED_MOVE_BLEND_RATIO

```c
// 0xE0B32438927A18FF
void _CLEAR_PED_DESIRED_MOVE_BLEND_RATIO(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD390",
 "calls": 74,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x044BD390->0x044f76e0: zeros word +0x2741 via SharedBy2_SetPedDesiredMoveBlendRatio (exact inverse of SET_PED_DESIRED_MOVE_BLEND_RATIO at 0x044C3900); paired 46x with _CLEAR_PED_MAX_MOVE_BLEND_RATIO. True C++ order: ClearPausemapCoords < this < ClearPedSecondaryTask."
}
```
