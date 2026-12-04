---
ns: MISC
aliases: ["_OVERRIDE_PLAYER_PED_MODE", "_OVERRIDE_PLAYER_PED_TEXTURE_QUALITY"]
confidence: rage.tools estimate low
---
## _ON_SHOP_MENU_TOGGLED

```c
// 0x1AA4540B8F029320
void _ON_SHOP_MENU_TOGGLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8E790",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: (bool) posts the player-appearance metric via 142635730 with reason table[b^3] (2 enter/3 exit), same builder as 0x07B8/0xEF80; only caller is the shop_controller_menu class (1 on enter, 0 on exit); window NUM_CRIMES_SUPPRESSED..PAUSE_SCRIPT_TIMER"
}
```
