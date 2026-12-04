---
ns: AUDIO
aliases: ["_ADD_AUDIO_EVENT_WITH_ARGS", "_ACTIVITY_SEND_EVENT_WITH_ARGS"]
confidence: rage.tools r1-medium
---
## _ADD_BLACKBOARD_DATA_ARRAY

```c
// 0xF03D6B0B7AB5351B
void _ADD_BLACKBOARD_DATA_ARRAY(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF07D0",
 "calls": 20,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Packs a script object[] (int/float/bool/HashString/localised string) and stores it at (group,key) in typed map 147efe980 (as BC14/ED6B). Kept: family unified on BLACKBOARD; getter BC92 and remover BF1F renamed to match. Window holds."
}
```
