---
ns: AUDIO
aliases: ["_REGISTER_SPEECH_CONTEXT_BLOCK", "_REGISTER_TIMED_AUDIO_HASH"]
confidence: rage.tools iter2-medium
---
## _REGISTER_TIMED_AUDIO_SCENE

```c
// 0xC76DC72F6AB0DF3F
void _REGISTER_TIMED_AUDIO_SCENE(Hash p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF7C00",
 "calls": 133,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Adds/updates a 0x30 entry (hash, game time+ms or -1, p2, player pos) in list 147efe968 and map 147efe970; the same hashes are later tested with IS_AUDIO_SCENE_ACTIVE and removed by 0xD103; calls pass (scene, 16000, -13)"
}
```
