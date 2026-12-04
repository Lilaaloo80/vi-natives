---
ns: AUDIO
aliases: ["_CLEAR_CURRENT_SPEECH_FOR_ENTITY"]
confidence: rage.tools estimate low
---
## _CLEAR_CURRENT_AUDIO_SETTINGS_FOR_ENTITY

```c
// 0xBEFA10375C914966
BOOL _CLEAR_CURRENT_AUDIO_SETTINGS_FOR_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF2990",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: removes this script's entry (stride 0x18, count +0x5c) from the entity radio emitter's +0x58 override stack, the stack 0xFCBF pushes the 0x121 object onto; true when an audio entity exists. Window ClearConversationLineHistory..ClearDialogueHistory."
}
```
