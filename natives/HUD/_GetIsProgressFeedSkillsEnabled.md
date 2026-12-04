---
ns: HUD
aliases: ["_GET_IS_SETTING_ENABLED_5"]
confidence: rage.tools estimate low
---
## _GET_IS_PROGRESS_FEED_SKILLS_ENABLED

```c
// 0xD6634C05C27530A1
BOOL _GET_IS_PROGRESS_FEED_SKILLS_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044BEB40",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: settings byte +0x380 AND master +0x37c; meditationminigame and discoverables return before posting a _PLAY_HUD_MESSAGE_12 progress message when false. Sub-option noun guessed."
}
```
