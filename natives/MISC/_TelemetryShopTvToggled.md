---
ns: MISC
aliases: ["TELEMETRY_SHOP_ITEM_PREVIEW", "_TELEMETRY_SHOP_ITEM_PREVIEW"]
confidence: rage.tools estimate low
---
## _TELEMETRY_SHOP_TV_TOGGLED

```c
// 0x7880016D630AF556
void _TELEMETRY_SHOP_TV_TOGGLED(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CB0C0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: accepts only tv_off 0x7BD73A0E / tv_on 0x9A964E0F (decoded), sends metric 0xa0ad273b with on-bool and the entity archetype; shared TV prompt callbacks call it. SHOP forced by window SHOP_ITEM_EQUIPPED < x < SHOP_WARDROBE."
}
```
