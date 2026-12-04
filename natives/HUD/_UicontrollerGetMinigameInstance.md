---
ns: HUD
aliases: ["_UICONTROLLER_GET_INSTANCE"]
confidence: rage.tools iter2-medium
---
## _UICONTROLLER_GET_MINIGAME_INSTANCE

```c
// 0x38BD81969E74099C
Any _UICONTROLLER_GET_MINIGAME_INSTANCE();
```

## Return value

## Research
```json
{
 "rva": "0x044CD400",
 "calls": 15,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Ensures databinding class 0x3CD727ECA16C505B (1444cf5e0) and returns the shared refcounted object at 149e249b8; scripts (meditation, secure, heists) call its Method_2/3/4/8, UpdateControl, StartGame, EndGame. Sorts _UIAPP_* < x < _UILOG_*."
}
```
