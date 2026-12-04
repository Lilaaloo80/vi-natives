---
ns: UIEVENTS
aliases: ["_EVENTS_UI_PAUSE_ALL", "_EVENTS_UI_PEEK_CLEAR_MESSAGE"]
confidence: rage.tools estimate low
---
## _EVENTS_UI_NOTIFY_RESET

```c
// 0xAA84235DDC85AA11
void _EVENTS_UI_NOTIFY_RESET();
```

## Research
```json
{
 "rva": "0x044CCB60",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: resets block +0x180 of UI singleton 149e24e00 (zero +0x188/+0x198, flag +0x1e8, fresh empty text +0x190); PEEK/POP use another object (149e249a8). gamemodes calls it after vehicle rename/swap. Window forces EventsUiNotifyObjectChanged < x < EventsUiPeek."
}
```
