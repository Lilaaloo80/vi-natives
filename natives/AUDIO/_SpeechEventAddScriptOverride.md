---
ns: AUDIO
aliases: ["_SPEECH_ADD_GROUP_REQUEST", "_SOUND_ADD_SCRIPT_REQUEST"]
confidence: rage.tools iter2-medium
---
## _SPEECH_EVENT_ADD_SCRIPT_OVERRIDE

```c
// 0xA029C510F280295A
void _SPEECH_EVENT_ADD_SCRIPT_OVERRIDE(int p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF9900",
 "calls": 1311,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Adds/updates {event 1..96, mode, bool} in the calling script's audio list +0x198 and links it into sorted global list 14aa27210; _SPEECH_EVENT_REMOVE_SCRIPT_OVERRIDE (920E) removes it, 485 paired calls; sorts just before it."
}
```
