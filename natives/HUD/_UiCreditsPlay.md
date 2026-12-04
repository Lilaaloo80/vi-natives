---
ns: HUD
aliases: ["_START_CREDITS_SECTION"]
confidence: rage.tools exe-ghidra-medium
---
## _UI_CREDITS_PLAY

```c
// 0xC05AC6E32BFBAC7F
BOOL _UI_CREDITS_PLAY(int creditsHash);
```

## Parameters
* **creditsHash**:

## Return value

## Research
```json
{
 "rva": "0x044CE350",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts the hash to the UI screen joaat Credits (0xA053BDA2) via FUN_1423098a0 on the UI manager shared with _UI_CREDITS_START/_RELEASE, returns success; finalecredits calls it with 0x1B7285FE then marks credits started and triggers music."
}
```
