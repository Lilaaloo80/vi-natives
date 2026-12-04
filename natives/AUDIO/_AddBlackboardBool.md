---
ns: AUDIO
aliases: ["_ACTIVATE_AUDIO_STATE_FLAG", "_ACTIVITY_SEND_EVENT_BOOL"]
confidence: rage.tools estimate low
---
## _ADD_BLACKBOARD_BOOL

```c
// 0xBC148C5D06C16D55
void _ADD_BLACKBOARD_BOOL(Hash p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF0780",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: inserts/replaces a boxed bool at (group,key) in two-level map 147efe980 unless audio script flag 147eff158; read by BA3C, dropped by BF1F. storyhubs (0xD980A72D,0x5DC44E7F,state==4). Noun guessed; Add forced by window."
}
```
