---
ns: CAMERA
confidence: rage.tools estimate low
---
## _GET_GAMEPLAY_CAM_STATE_FOR_HASH

```c
// 0xB701846E24BBE5E4
int _GET_GAMEPLAY_CAM_STATE_FOR_HASH(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD2020",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: director (145073c10) +0x238 list (+0x1ec/+0x1f0) searched for an item whose def +8 == hash; returns 0 none, 1/2 active blending/full (phase>0.999999), 3/4 inactive/zero (phase<1e-6). Scripts pass 0xCF3F603E,0 and accept 0 or 4."
}
```
