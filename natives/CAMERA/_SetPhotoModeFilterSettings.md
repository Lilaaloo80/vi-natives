---
ns: CAMERA
confidence: rage.tools estimate low
---
## _SET_PHOTO_MODE_FILTER_SETTINGS

```c
// 0xE7F3E8D743D569FC
void _SET_PHOTO_MODE_FILTER_SETTINGS(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045070E0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: writes the 32-byte block to camera object 0x1498c14c8 +0x390 (time<1) or as blend target +0x3b0 with start time and duration +0x428; setter of 0x27CA's block. Window forbids SET_PLAYER_DEFAULT_*; noun FILTER_SETTINGS shared with 0x27CA"
}
```
