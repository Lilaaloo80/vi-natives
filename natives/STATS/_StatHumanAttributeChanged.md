---
ns: STATS
aliases: ["_STAT_CHARACTER_PROPERTY_EVENT"]
confidence: rage.tools iter1-medium
---
## _STAT_HUMAN_ATTRIBUTE_CHANGED

```c
// 0xEBAF6C9480F85AE3
void _STAT_HUMAN_ATTRIBUTE_CHANGED(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04463B50",
 "calls": 30,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04463B50->0x0447cc90->0x143336240 posts 3-int stats event to pool 0x148568a78 / queue 0x14a922f98. gamemodes calls 30x after _LOG_PLAYER_PROGRESS with (character, Hash('weight'|'muscle'|'FOCUS'), level); sorts cleanly between _STAT_HOBBY_END and _STAT_HUNTER_ITEM_SOLD."
}
```
