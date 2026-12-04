---
ns: CAMERA
confidence: rage.tools estimate low
---
## _TRIGGER_GAMEPLAY_CAM_RESET

```c
// 0x9EFCFC119E5203FE
void _TRIGGER_GAMEPLAY_CAM_RESET();
```

## Research
```json
{
 "rva": "0x03CD9770",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: (): on the gameplay camera director clears bytes +0xb85/+0xb8b and, if +0xb8b was 1 and +0xb70~0, ors 0x4c into flags +0xc4 of its +0x238 camera; called after unfreezing the player. After _TRIGGER_CINEMATIC_CAM_EXIT"
}
```
