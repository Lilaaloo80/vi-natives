---
ns: AUDIO
aliases: ["REGISTER_SCRIPT_WITH_AUDIO"]
confidence: rage.tools r2-medium
---
## _REGISTER_AUDIO_SCENE

```c
// 0x53B5B8096C181FAB
void _REGISTER_AUDIO_SCENE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF7AA0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Demoted official: 141c18e90 inserts the hash (def via 142f05450, 0x20 entry) into map 147efe930 that IS_AUDIO_SCENE_ACTIVE reads and 8B89 _UNREGISTER_AUDIO_SCENE erases; queues it if audio not ready. GTA V name takes a bool. Fits AnimScene<x<Scripted."
}
```
