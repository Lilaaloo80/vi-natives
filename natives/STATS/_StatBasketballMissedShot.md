---
ns: STATS
aliases: ["_STAT_ADD_COLLECTABLE_FOUND", "_STAT_ADD_MISSED_SHOT"]
confidence: rage.tools iter2-medium
---
## _STAT_BASKETBALL_MISSED_SHOT

```c
// 0xD7D9EBB90AF11F8F
void _STAT_BASKETBALL_MISSED_SHOT();
```

## Research
```json
{
 "rva": "0x044633A0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "No args, posts empty stats event to pool 0x148568a78. story000 basketball: made branch calls _STAT_BASKETBALL_SHOT_MADE, else branch calls this and resets the streak; sorts AddAreaEvent..BasketballShotMade."
}
```
