---
ns: AUDIO
confidence: rage.tools estimate low
---
## _SET_ACTIVE_SCENE_AUDIO_HASH

```c
// 0x19DE3EEC8CAE3A6A
void _SET_ACTIVE_SCENE_AUDIO_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BFAC30",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf, stores the hash in DAT_14aaf3d1c, which gates audio events written into the music slot maps 0x14aaf3d20..; clublaunchparty passes the anim-scene hash right after creating it; 0xF905 zeroes it."
}
```
