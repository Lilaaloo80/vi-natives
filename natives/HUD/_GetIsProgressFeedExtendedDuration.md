---
ns: HUD
aliases: ["_GET_IS_SETTING_ENABLED_2"]
confidence: rage.tools estimate low
---
## _GET_IS_PROGRESS_FEED_EXTENDED_DURATION

```c
// 0xBFCFFA7EB291CB6F
BOOL _GET_IS_PROGRESS_FEED_EXTENDED_DURATION();
```

## Return value

## Research
```json
{
 "rva": "0x044BEA50",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: profile settings byte +0x37b, not gated by master +0x37c; gamemodes registers a 15000 ms script timer when true, 3000 ms otherwise (longer on-screen time). Noun guessed."
}
```
