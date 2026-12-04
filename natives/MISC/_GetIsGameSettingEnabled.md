---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_IS_GAME_SETTING_ENABLED

```c
// 0xAF1BDB6B235E0019
BOOL _GET_IS_GAME_SETTING_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044BE950",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns byte +0x375 of the profile settings object (0x14aad3ce0 +8, vfunc +0x48), the block whose +0x376..+0x382 bytes other HUD feed/setting getters read; story000 returns early when false. Which option is unknown."
}
```
