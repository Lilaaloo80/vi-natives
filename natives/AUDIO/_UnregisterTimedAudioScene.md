---
ns: AUDIO
aliases: ["_UNREGISTER_SPEECH_CONTEXT_BLOCK"]
confidence: rage.tools r1-medium
---
## _UNREGISTER_TIMED_AUDIO_SCENE

```c
// 0xD103E595AE436C39
void _UNREGISTER_TIMED_AUDIO_SCENE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BFAA00",
 "calls": 173,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes the hash from list 147efe964/968 and map 147efe970, exactly what C76D _REGISTER_TIMED_AUDIO_SCENE fills (5BAB uses list 147efeeb8). Twin noun; unregister block then sorts 8B89<FE4F<3C7E<8F6C<D103 like the registers. Name freed for 8B89."
}
```
