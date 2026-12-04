---
ns: MISC
aliases: ["_TELEMETRY_SHOP_LOADOUT_CHANGE"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_SHOP_WARDROBE_CHANGE

```c
// 0xEF80ED90D5803629
void _TELEMETRY_SHOP_WARDROBE_CHANGE(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CB120",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(Guid) builds the player-appearance metric with hash 0x350BCC77 = joaat('wardrobe') via 142635730 (twin of 0x07B8); called only from the menu_wardrobe class with its session Guid after outfit commits; sorts after SHOP_ITEM_*"
}
```
