---
ns: HUD
aliases: ["_SET_MISSION_HUD_ICON_VISIBLE", "_SET_MISSION_HUD_ITEM_DIM"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_ITEM_COUNTER_VISIBLE

```c
// 0xA3F41E9C9B19696D
void _SET_MISSION_HUD_ITEM_COUNTER_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD640",
 "calls": 21,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model byte +0x19d with notify; scripts set 1 right after writing an int to model f_24 (mirror f_20), 0 on tracker suppression/teardown. Keeps exe order caption < content < counter < _ITEM_METER_PROGRESS."
}
```
