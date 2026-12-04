---
ns: AUDIO
aliases: ["_IS_ENTITY_AUDIO_EMITTER_ACTIVE"]
confidence: rage.tools iter2-medium
---
## _IS_ENTITY_AUDIO_EMITTER_ENABLED

```c
// 0x74C4241B2912BA19
BOOL _IS_ENTITY_AUDIO_EMITTER_ENABLED(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF5710",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Finds the entity's audio emitter entry whose +0x18 equals the hash (0 = first) and reads its state from map 149e71c50, the map _SET_ENTITY_AUDIO_EMITTER_ENABLED writes; scripts test it right after that setter. Getter twin."
}
```
