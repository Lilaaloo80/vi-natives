---
ns: HUD
aliases: ["_SET_MISSION_HUD_TIMER_PAUSED", "_SET_MISSION_HUD_ALERT_ACTIVE"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_ITEM_STYLE_ALERT

```c
// 0xB819FB65FCC30E80
void _SET_MISSION_HUD_ITEM_STYLE_ALERT(BOOL toggle);
```

## Parameters
* **toggle**:

## Research
```json
{
 "rva": "0x044CD820",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission-HUD model bool +0x1a0; scripts set 0 then 1 to retrigger and set 1 with mode flags f_6E/f_6F. At 0x044CD820 between ITEM_STRIKE_THROUGH and ITEM_SUBTITLE_STRING: ALERT_ACTIVE broke order; noun a guess."
}
```
