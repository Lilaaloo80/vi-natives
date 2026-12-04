---
ns: STATS
aliases: ["_STAT_SESSION_BEGIN", "_STAT_RECORD_SESSION_BEGIN"]
confidence: rage.tools iter1-medium
---
## _STAT_PARTNER_ACTIVITY_START

```c
// 0x8391FDAE5B27208F
void _STAT_PARTNER_ACTIVITY_START();
```

## Research
```json
{
 "rva": "0x04464510",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04464510->0x0447c420 posts empty stats event (ctor 0x14332d080) to pool 0x148568a78. Single caller gamemodes.story000:146038 starts protagonist+partner session (_GET_PARTNER_PLAYER_CHARACTER_HASH, goal context 0xBB2F537F); sorts before 0x04464550 (_STAT_PLAYER_ARRESTED)."
}
```
