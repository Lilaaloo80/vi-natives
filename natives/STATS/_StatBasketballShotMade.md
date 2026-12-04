---
ns: STATS
aliases: ["_STAT_ADD_COLLECTABLE_PROGRESS", "_STAT_ADD_SHOT_DISTANCE"]
confidence: rage.tools iter1-high
---
## _STAT_BASKETBALL_SHOT_MADE

```c
// 0xE5F42E6CF2823D3F
void _STAT_BASKETBALL_SHOT_MADE(Hash p0, Hash p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044633E0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044633E0->0x0447d200->0x1433336e0 posts (hash,hash,float) stats event to pool 0x148568a78. shared.story000:23440 passes Hash('shot') or 0x316AA0E2 (joaat 'layup') + distance, then reads 0x8E6EA1B9 (joaat 'streak'); paired with missed-shot 0x044633A0 before _STAT_BLOCK_."
}
```
