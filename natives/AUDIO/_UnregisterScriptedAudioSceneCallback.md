---
ns: AUDIO
aliases: ["_UNSUBSCRIBE_AUDIO_BANK_REQUEST_CALLBACK", "_UNSUBSCRIBE_SCRIPT_AUDIO_BANK_REQUEST_CALLBACK"]
confidence: rage.tools estimate low
---
## _UNREGISTER_SCRIPTED_AUDIO_SCENE_CALLBACK

```c
// 0x8F6C949BE6E14A40
void _UNREGISTER_SCRIPTED_AUDIO_SCENE_CALLBACK(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BFA9B0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: same removal code as 3C7E; scripts pass the delegate earlier given to D3DC, after releasing the scene registration. Sorts after 3C7E, before 0xD103."
}
```
