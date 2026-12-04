---
ns: GRAPHICS
aliases: ["ENABLE_MOVIE_SUBTITLES"]
confidence: rage.tools estimate low
---
## _ENABLE_PLAYER_VIEW_EFFECT

```c
// 0xCBF612621AD6D7E4
void _ENABLE_PLAYER_VIEW_EFFECT(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C07EF0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf setter of render global byte 14ab43358. Script turns it off once IS_FIRST_PERSON_CAMERA_ACTIVE and on again in cleanup. Window ENABLE_ENTITYMASK..ENABLE_PROCOBJ_CREATION, after _ENABLE_PED_GROUP_INDEPENDENCE; noun guessed"
}
```
