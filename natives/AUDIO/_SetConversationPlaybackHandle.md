---
ns: AUDIO
aliases: ["_SET_CONVERSATION_FOCUS"]
confidence: rage.tools estimate low
---
## _SET_CONVERSATION_PLAYBACK_HANDLE

```c
// 0xB953E92F0DCD3D3A
void _SET_CONVERSATION_PLAYBACK_HANDLE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF87E0",
 "calls": 254,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf, conversation manager 14ab739c0 +0xc20 = conversation id; script conversation helper calls it after _PLAY_SCRIPTED_CONVERSATION when play flag 32 is set. Sorts _SET_CONVERSATION_PARTICIPANT_VEHICLE < x < _SET_CONVERSATION_SINGLE_LINE."
}
```
