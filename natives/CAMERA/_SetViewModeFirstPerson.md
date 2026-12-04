---
ns: CAMERA
aliases: ["_SET_VIEW_MODE_OVERRIDE", "_SET_VIEW_STREAMING_MODE"]
confidence: rage.tools iter2-medium
---
## _SET_VIEW_MODE_FIRST_PERSON

```c
// 0xF800DCFF50A3EC2B
void _SET_VIEW_MODE_FIRST_PERSON(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD8C10",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Camera-control object (key 0x2b95ea5e): stores toggle*2 into view mode +0x98, old value to +0x9C; _IS_IN_FULL_FIRST_PERSON_MODE tests +0x98==2. Scripts pass 0 with STOP_CODE_GAMEPLAY_HINT. Window SET_VEHICLE_POPULATION_BUDGET..SHAKE_CAM."
}
```
