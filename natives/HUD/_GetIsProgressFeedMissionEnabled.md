---
ns: HUD
aliases: ["_GET_IS_SETTING_ENABLED_3"]
confidence: rage.tools estimate low
---
## _GET_IS_PROGRESS_FEED_MISSION_ENABLED

```c
// 0x4DD86ACDC0807F1A
BOOL _GET_IS_PROGRESS_FEED_MISSION_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044BEAA0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: settings byte +0x37f AND master +0x37c; story000 tests it with _GET_IS_PROGRESS_NOTIFICATIONS_ENABLED before building a Hash(\"progress\") UI message. Sub-option noun guessed."
}
```
