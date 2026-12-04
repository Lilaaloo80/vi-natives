---
ns: AUDIO
aliases: ["_RELEASE_SCRIPT_AUDIO_HANDLE"]
confidence: rage.tools estimate low
---
## _REGISTER_SCRIPTED_AUDIO_SCENE_CALLBACK

```c
// 0xD3DCFAF693C353C9
void _REGISTER_SCRIPTED_AUDIO_SCENE_CALLBACK(Any* p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF7BA0",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: as 0207 but command kind 1; registered beside REGISTER_SCRIPT_WITH_AUDIO(scene) and the delegate receives (scene, IS_AUDIO_SCENE_ACTIVE); 8F6C removes it at cleanup."
}
```
