---
ns: HUD
aliases: ["_GET_IS_SETTING_ENABLED_6"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_IS_PROGRESS_NOTIFICATIONS_ENABLED

```c
// 0x142630B569C4048E
BOOL _GET_IS_PROGRESS_NOTIFICATIONS_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044BEB90",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "FUN_1444f5f70: user settings byte +0x37c, the master the other progress toggles AND with; droneracinghub and shared.story000 return early when false before building a Hash(\"progress\") UI message."
}
```
