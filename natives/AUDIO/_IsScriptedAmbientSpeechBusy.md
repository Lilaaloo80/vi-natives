---
ns: AUDIO
confidence: rage.tools estimate low
---
## _IS_SCRIPTED_AMBIENT_SPEECH_BUSY

```c
// 0x3228AB1245B77A2D
BOOL _IS_SCRIPTED_AMBIENT_SPEECH_BUSY();
```

## Return value

## Research
```json
{
 "rva": "0x04BF67B0",
 "calls": 8,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns NOT byte 14a9fbdd3, the idle flag _PLAY_AMBIENT_SPEECH_WITH_PARAMS consumes and restores and the law-report queue clears. Scripts call _PLAY_AMBIENT_SPEECH_WITH_PARAMS only when false."
}
```
