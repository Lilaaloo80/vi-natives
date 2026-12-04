---
ns: CAMERA
confidence: rage.tools estimate low
---
## _IS_VEHICLE_CAM_RENDERING

```c
// 0x7989721DEFD1FBB7
BOOL _IS_VEHICLE_CAM_RENDERING();
```

## Return value

## Research
```json
{
 "rva": "0x03CD4BE0",
 "calls": 10,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 14510c6b0 on system 0x2b95ea5e: far-draw override +0xdc/+0xdb, else +0xd9 (written by _SET_VEHICLE_CAM_OVERRIDE), and system 0x22d241f4 +0x132 bit 2 clear. Scripts call it in place of IS_CAM_RENDERING; when false they call SET_FAR_DRAW_VEHICLES."
}
```
