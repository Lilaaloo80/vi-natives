---
ns: HUD
aliases: ["_GET_IS_SETTING_ENABLED_1"]
confidence: rage.tools estimate low
---
## _GET_IS_PROGRESS_FEED_ACTIVITY_ENABLED

```c
// 0x4D0BFDB9EB2EF3F4
BOOL _GET_IS_PROGRESS_FEED_ACTIVITY_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044BEA00",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: profile settings byte +0x384 AND master +0x37c (the byte _GET_IS_PROGRESS_NOTIFICATIONS_ENABLED reads); gamemodes returns before posting an activity message when false. Sub-option noun guessed."
}
```
