---
ns: AUDIO
aliases: ["SET_ENTITY_SOUND_PRESET"]
confidence: rage.tools estimate low
---
## _SET_HORN_AUDIO_TYPE

```c
// 0x49A52CDA1FAD0F2E
BOOL _SET_HORN_AUDIO_TYPE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF8A80",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: for a local non-ped audio entity writes the int to +0x380 and returns 1; one call, from a radio-device class setter. Noun unproven; the window SetGrassCullSphere..SetHornEnabled (span 1) allows only SetGr*/SetH* names."
}
```
