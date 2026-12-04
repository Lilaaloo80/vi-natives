---
ns: MISC
aliases: ["_ON_EXIT_GAME_MODE"]
confidence: rage.tools estimate low
---
## _OVERRIDE_CURRENT_GAME_MODE_DATA

```c
// 0x4D96E0CBD540401B
void _OVERRIDE_CURRENT_GAME_MODE_DATA(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C0F8C0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: unless rec[0]==joaat DEFAULT, copies a 24-byte record into game mode manager 14aae3b70 +0x10c..+0x11c (snapshotted to +0x17c by the mode switch path); shared.cs passes &entry.f_5C from the mode list. Noun guessed."
}
```
