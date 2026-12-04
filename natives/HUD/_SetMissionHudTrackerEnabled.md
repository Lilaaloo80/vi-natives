---
ns: HUD
aliases: ["_SET_MISSION_HUD_TRACKER_ACTIVE", "_SET_MISSION_HUD_ITEM_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_TRACKER_ENABLED

```c
// 0x9C03F8DA7678F4D7
void _SET_MISSION_HUD_TRACKER_ENABLED(BOOL toggle);
```

## Parameters
* **toggle**:

## Research
```json
{
 "rva": "0x044CDFC0",
 "calls": 22,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission-HUD model bool +0x19c; set 1 on item creation, cleared with PROGRESS/TRACKER_METER/TRACKER_PROMPT visibility. At 0x044CDFC0 between TIMER_DURATION and TRACKER_METER_VISIBLE: ITEM_ENABLED broke order."
}
```
