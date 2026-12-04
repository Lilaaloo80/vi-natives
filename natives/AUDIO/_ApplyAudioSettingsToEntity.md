---
ns: AUDIO
confidence: rage.tools estimate low
---
## _APPLY_AUDIO_SETTINGS_TO_ENTITY

```c
// 0xFCBF9A1833FF0D29
BOOL _APPLY_AUDIO_SETTINGS_TO_ENTITY(Entity p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BF1140",
 "calls": 11,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: (entity,hash,bool) resolves a type-0x121 game object and pushes it onto the entity radio emitter's +0x58 override stack, the radio-override struct's f_18 slot; scripts pass the same hash as that f_18 after _PUSH_ENTITY_RADIO_OVERRIDE. Twin of 0xBEFA."
}
```
