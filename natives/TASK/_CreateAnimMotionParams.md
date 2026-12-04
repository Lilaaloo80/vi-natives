---
ns: TASK
aliases: ["_CREATE_ANIM_REQUEST_SET"]
confidence: rage.tools estimate low
---
## _CREATE_ANIM_MOTION_PARAMS

```c
// 0x6E04B883D77C49A1
Any _CREATE_ANIM_MOTION_PARAMS();
```

## Return value

## Research
```json
{
 "rva": "0x04952E00",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 1458ee3d0 allocates a pool 0x149fed8f8 object; anim program wraps it and calls its class methods SetFaceDirection (joaat proved) and ~13 float setters, then passes it as arg 2 of both 0xE977 node builders. Unsorted anim-item block"
}
```
