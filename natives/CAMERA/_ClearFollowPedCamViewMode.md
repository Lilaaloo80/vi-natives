---
ns: CAMERA
aliases: ["ASSISTED_MOVEMENT_FLUSH_ROUTE", "_CLEAR_GAMEPLAY_CAM_SCRIPT_STATE"]
confidence: rage.tools iter2-high
---
## _CLEAR_FOLLOW_PED_CAM_VIEW_MODE

```c
// 0x94C7B901D0D198CD
void _CLEAR_FOLLOW_PED_CAM_VIEW_MODE();
```

## Research
```json
{
 "rva": "0x03CCE2B0",
 "calls": 42,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "1441f8e60: view-mode singleton 0x2b95ea5e +0xd0 = 0. SET_FOLLOW_PED_CAM_VIEW_MODE (1441f8e40) sets +0xd0=1 and +0xb4=mode; the view-mode getter returns +0xb4 only while +0xd0. Scripts call it at teardown. Sorts _CLEAR_FAR_DRAW_VEHICLES < x."
}
```
