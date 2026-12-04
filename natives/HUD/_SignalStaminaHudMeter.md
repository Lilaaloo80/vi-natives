---
ns: HUD
aliases: ["_SHOW_HUD_PROGRESS_COMPLETE", "_SIGNAL_GAMEPLAY_MODE_RESET"]
confidence: rage.tools iter1-medium
---
## _SIGNAL_STAMINA_HUD_METER

```c
// 0xB8FF9C2BD602D457
void _SIGNAL_STAMINA_HUD_METER();
```

## Research
```json
{
 "rva": "0x044C4090",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x044C4090->0x044ed4f0: broadcasts (1,3,0,0) on HUD meter/core bus 0x149e24ba0 (1=stamina core as in _SET_PLAYER_STAMINA_BOOST_ACTIVE, sibling of _NOTIFY_HUD_METER_CHANGED event 2); called after 500ms hold; NOT SHUTDOWN_AND_LAUNCH_SINGLE_PLAYER_GAME."
}
```
