---
ns: GRAPHICS
confidence: rage.tools iter1-medium
---
## _MODIFY_GLOBAL_EFFECT_STRENGTH

```c
// 0x54BD042C5F2699A4
void _MODIFY_GLOBAL_EFFECT_STRENGTH(float p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C0F700",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C0F700->0x03C2AEF0: stores target fRam147658390=target and rate fRam147658398=(target-cur)/durationMs; base twin of 0x03C0F6B0 (_MODIFY_GLOBAL_EFFECT_STRENGTH_TO_ZERO). shared.cs passes (1.0f, 10000) after _CREATE_SCRIPT_AREA. Not MOVE_VEHICLE_DECALS."
}
```
