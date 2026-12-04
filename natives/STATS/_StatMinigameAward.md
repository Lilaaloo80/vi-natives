---
ns: STATS
aliases: ["_STAT_MINIGAME_EVENT", "_STAT_RECORD_MINIGAME_AWARD"]
confidence: rage.tools iter2-medium
---
## _STAT_MINIGAME_AWARD

```c
// 0x82858323ADB3CCB8
void _STAT_MINIGAME_AWARD(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044642B0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Posts one-int stats event via 143334270; only caller meditationminigame passes 0x8335543E/0x64A7F37A beside Hash(awards) award UI and a forwarded hash; sorts before _STAT_MISSION_START."
}
```
