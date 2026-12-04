---
ns: MISC
aliases: ["STOP_ALL_SCRIPT_SHAKES", "_START_SC_DEEPLINK"]
confidence: rage.tools iter2-medium
---
## _START_NEW_STORY_MODE

```c
// 0x0AA7656EB23C0C68
void _START_NEW_STORY_MODE();
```

## Research
```json
{
 "rva": "0x03CD9150",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Builds args {Mode (0x68155C83) = string 0x1467896cc, newgame (0x2B57C86D)} and launches 0x5B5EEFFE story000 via 142931c20, as _CONTINUE_STORY_MODE does minus newgame; gamemodes calls it for menu item 0xFABAC191. Sorts after _START_DOOR_SWING_*."
}
```
