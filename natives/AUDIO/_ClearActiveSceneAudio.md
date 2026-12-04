---
ns: AUDIO
confidence: rage.tools estimate low
---
## _CLEAR_ACTIVE_SCENE_AUDIO

```c
// 0xF9059D2F1C83F07A
void _CLEAR_ACTIVE_SCENE_AUDIO();
```

## Research
```json
{
 "rva": "0x04BFAC80",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: zeroes DAT_14aaf3d1c (set by 0x19DE) and clears slot maps 0x14aaf3d20/da0/e20 and buffers 0x14aaf3ec0..f08; storyhubs calls it after _STOP_ALL_SCRIPTED_CONVERSIONS, moneyescort in cleanup."
}
```
