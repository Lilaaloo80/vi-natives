---
ns: MISC
aliases: ["REQUEST_WEAPON_HIGH_DETAIL_MODEL"]
confidence: rage.tools estimate low
---
## _NOTIFY_PLAYER_EQUIPMENT_TELEMETRY

```c
// 0xECA8AB6AC51AEF1F
void _NOTIFY_PLAYER_EQUIPMENT_TELEMETRY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8C0C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: calls 142638e90(4, guid): the player-item metric builder of _TELEMETRY_SHOP_ITEM_EQUIPPED (7) and _WARDROBE_CHANGE (9), metric 0x655F463E. No model request; REQUEST_WEAPON_* would sort after REQUEST_WAYPOINT_RECORDING. Fits MODIFY<x<OVERRIDE band."
}
```
