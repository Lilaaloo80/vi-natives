---
ns: AUDIO
confidence: rage.tools iter2-medium
---
## _SET_AMBIENT_EMITTER_RADIO_VOLUME

```c
// 0xC7AD452EE867FB7E
BOOL _SET_AMBIENT_EMITTER_RADIO_VOLUME(Hash p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF82B0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Store-0 emitter by hash; clamps the float to 0..1 and pushes it on the +0x48 float stack, the same builder/applier (140177340/14246fe80) the entity radio volume setter 0x3ABE uses; scripts pass 0.5/0.65 after 0x0D4C."
}
```
