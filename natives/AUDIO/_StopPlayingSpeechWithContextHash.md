---
ns: AUDIO
aliases: ["_STOP_PERSCHAR_SPEECH"]
confidence: rage.tools estimate low
---
## _STOP_PLAYING_SPEECH_WITH_CONTEXT_HASH

```c
// 0x965193DF5816D9E3
void _STOP_PLAYING_SPEECH_WITH_CONTEXT_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF9B50",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: under rw-lock 14ab45ca8 walks 23 scripted speech slots at 14ab44500 and stops each active type-4 slot whose hash matches; scripts pass 0x2D76A6BF. Window STOP_CURRENT_PLAYING_SPEECH..TAKE_OWNERSHIP_OF_ANIM_SCENE"
}
```
