---
ns: STATS
aliases: ["_STAT_VIEWED_SHOP_CATEGORY", "_STAT_RECORD_VIEWED_SHOP_CATEGORY"]
confidence: rage.tools estimate low
---
## _STAT_RECORD_WANTED_HEAT_LOST

```c
// 0x96EBBC979964A1E8
void _STAT_RECORD_WANTED_HEAT_LOST(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044647A0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: posts a one-hash stats message (1433316c0); shared.cs law-heat machine passes 0xD96BFFE7/'vehicle'/'clothing'/'partner' as each heat element is cleared (beside _APPLY_APPEARANCE_HEAT, _CONFIGURE_CLOTHING_HEAT) and 'All' when heat ends"
}
```
