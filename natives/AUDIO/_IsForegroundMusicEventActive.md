---
ns: AUDIO
aliases: ["_IS_FRONTEND_AUDIO_MIX_ACTIVE", "_IS_CURRENT_MUSIC_EVENT_ACTIVE"]
confidence: rage.tools estimate low
---
## _IS_FOREGROUND_MUSIC_EVENT_ACTIVE

```c
// 0x16F651EFEC6190D0
BOOL _IS_FOREGROUND_MUSIC_EVENT_ACTIVE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF57D0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: picks first active of four music slots 0x14aaf3d20..ea0 (picker shared with AUDIO_IS_MUSIC_PLAYING), looks the hash up and replays its on/off markers up to slot time; storyhubs waits on it. IsExecuting..IsFrontend."
}
```
