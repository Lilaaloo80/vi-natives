---
ns: ENTITY
aliases: ["_IS_ENTITY_AUDIO_ACTIVE"]
confidence: rage.tools estimate low
---
## _IS_ENTITY_DESTROYED

```c
// 0xB2170824FAB89C21
BOOL _IS_ENTITY_DESTROYED(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF4340",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: vehicle: damage component +0x70 >= 1.0; object: health +0x3BC == 0, fragment broken ratio or broken flag; else false. Script turns a radio prop off and disables interaction when true. Sits IsAmbientSpeechDisabled..IsPedPainAudioDisabled."
}
```
