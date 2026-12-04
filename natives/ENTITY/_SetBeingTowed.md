---
ns: ENTITY
aliases: ["_SET_CAN_ATTACH_TO_ENTITY"]
confidence: rage.tools iter1-medium
---
## _SET_BEING_TOWED

```c
// 0x2120C1A1A2CE9F84
void _SET_BEING_TOWED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C12760",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C12760->0x03C285A0: resolves entity, writes byte +0x70 of transport/attachment comp 0x144dc3fe0 (shared with _ATTACH_ENTITY_TO_TOW_TRUCK/SET_BOAT_ANCHOR); atmrobbery sets 1 before towing prop, vehicle scripts clear 0. Sorts before SET_BINK_MOVIE_AUDIO_FRONTEND."
}
```
