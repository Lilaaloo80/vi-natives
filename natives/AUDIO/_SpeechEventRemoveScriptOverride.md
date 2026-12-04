---
ns: AUDIO
aliases: ["_SPEECH_REMOVE_GROUP_REQUEST", "_SOUND_REMOVE_SCRIPT_REQUEST"]
confidence: rage.tools iter1-medium
---
## _SPEECH_EVENT_REMOVE_SCRIPT_OVERRIDE

```c
// 0x920E2B0799F57078
void _SPEECH_EVENT_REMOVE_SCRIPT_OVERRIDE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF9960",
 "calls": 1216,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BF9960->0x141985900 takes 1..96 (naSpeechEventType enum has 97 entries; 55=naSET_Friendly_Fire_React), removes entry from script audio list +0x198 and unlinks global list 0x14aa27214; paired 485x w/ 0XA029 in 0x378AC7BF.cs:329; NOT START_PRELOADED_CONVERSATION."
}
```
