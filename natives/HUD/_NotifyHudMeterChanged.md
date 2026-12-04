---
ns: HUD
aliases: ["_NOTIFY_HUD_HEALTH_STATE"]
confidence: rage.tools estimate low
---
## _NOTIFY_HUD_METER_CHANGED

```c
// 0xAD4B41008393E020
void _NOTIFY_HUD_METER_CHANGED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C12C0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: broadcasts (meter,2,0,0) on HUD meter bus 149e24ba0 (event 0 = boosts, 3 = _SIGNAL_STAMINA_HUD_METER). meter 0 next to GET_ENTITY_HEALTH, 3 after _CHANGE_PED_SPECIAL_ABILITY_METER. Run _MARK_SCRIPT_RESOURCE.. < x < _NOTIFY_MAP_AREA."
}
```
