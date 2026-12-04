---
ns: COLLECTABLE
confidence: rage.tools estimate low
---
## _TALLY_GET_COLLECTABLES_IN_GROUP

```c
// 0x526951D18539A63F
void _TALLY_GET_COLLECTABLES_IN_GROUP(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04468930",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: stats-tracker manager +0x2c8/+0x2d0 binary-searched by group hash; copies the group's item-hash array (+0x10, count +0x18) into the script array; story000 iterates it with _COLLECTABLE_GET_NUM_FOUND. TALLY only from window TakeScreenshot..Task."
}
```
