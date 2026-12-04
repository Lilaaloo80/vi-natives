---
ns: VEHICLE
aliases: ["_PRELOAD_ITEM_ASSET", "_SET_REQUIRED_ITEM_ASSET"]
confidence: rage.tools iter1-high
---
## _PRELOAD_MOD_ITEM_ASSET

```c
// 0x813BB26FB97959B2
void _PRELOAD_MOD_ITEM_ASSET(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8C600",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04A8C600(impl 0x4aa5870) binary-searches vehicle mod-item table 0x14ab83eb8 then preset table 0x14a922f18 for modItemHash and preloads its asset into Swiss table 0x148fe6888/890 (shared ONLY w/ _RELEASE_ITEM_ASSET 0xC75A). True O..P band (Play..RaiseConvertibleRoof)."
}
```
