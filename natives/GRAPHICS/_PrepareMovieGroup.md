---
ns: GRAPHICS
aliases: ["POSTFX_STOP_GROUP", "_PREPARE_MAP_ENTITY_GROUP"]
confidence: rage.tools iter1-medium
---
## _PREPARE_MOVIE_GROUP

```c
// 0x67F1BF9C5E9C0AA1
void _PREPARE_MOVIE_GROUP(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C0FD70",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C0FD70->0x03C2AC60: flushes singleton 0x14ab730b8 (0x1425e1a10), selects groupHash, preloads active 0xA0 entries via 0x141b39130->0x1418501e0 (shared with _SET_BINK_MOVIE_FROM_HASH); paired with 0x2FF1B85A20BAE9E1 in 0x1B8BD131.cs. Not PRELOAD_CLOUD_HAT."
}
```
