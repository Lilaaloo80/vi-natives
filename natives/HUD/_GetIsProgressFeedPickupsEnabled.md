---
ns: HUD
aliases: ["_GET_IS_SETTING_ENABLED_4"]
confidence: rage.tools estimate low
---
## _GET_IS_PROGRESS_FEED_PICKUPS_ENABLED

```c
// 0xA190A50FF5C54423
BOOL _GET_IS_PROGRESS_FEED_PICKUPS_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044BEAF0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: settings byte +0x382 AND master +0x37c; story000 returns unless notifications and this hold, then tallies collectables for a progress message. Noun guessed (collectable pickups)."
}
```
