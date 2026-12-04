---
ns: HUD
aliases: ["_SET_MISSION_HUD_MENU_SELECTION"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_MESSAGE_TITLE

```c
// 0x5759F88045FD963B
void _SET_MISSION_HUD_MESSAGE_TITLE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDB50",
 "calls": 17,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes int to a UI model and posts databinding change; scripts pass read_overlay title label (itemdb type 0x73186832, gallery page Method_5) before BAD6/21A8. Kept in SetMissionHud run: LIST_VISIBLE<x<NOTIFICATION_VISIBLE."
}
```
