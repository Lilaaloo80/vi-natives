---
ns: AUDIO
confidence: rage.tools estimate low
---
## _STOP_AUDIO_SCENE_BY_HASH

```c
// 0xB73045758BE4BD10
void _STOP_AUDIO_SCENE_BY_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BFAB90",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: nonzero hash removed from hashed set manager DAT_14ab5ce10 (beside _CANCEL_ALL_AUDIO_SCENES' 0x14ab5cdf8) that 0x3A04 inserts into; clublaunchparty stops 0x4066440E in cleanup, bankheistfinale stops what it started."
}
```
