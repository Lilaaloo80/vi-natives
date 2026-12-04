---
ns: AUDIO
confidence: rage.tools estimate low
---
## _AUDIO_ABORT_ALL_SCRIPT_SOUNDS

```c
// 0x4AE59B3EDA5FC337
void _AUDIO_ABORT_ALL_SCRIPT_SOUNDS();
```

## Research
```json
{
 "rva": "0x04BF11B0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: folded body 144c0fec0 shared by 4 natives: stops each of 23 scripted speech slots in state 4, police-report stop with 250 ms, sets flag +0x9e0. Called in case 3 of a 4-case outcome switch; distinct words of the 4 unknown"
}
```
