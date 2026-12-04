---
ns: MISC
aliases: ["GET_FRIENDLY_FIRE_OPTION", "_GET_GLOBAL_SETTINGS_HASH"]
confidence: rage.tools iter2-medium
---
## _GET_GLOBAL_SETTINGS_LOCATION_COUNT

```c
// 0x655434928AD8173A
int _GET_GLOBAL_SETTINGS_LOCATION_COUNT();
```

## Return value

## Research
```json
{
 "rva": "0x044FF470",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns +0x24 of the store at *0x149e25720: the element count of its location swiss table (+0x20 groups, +0x28 data) that 0x8C7E bounds its index by; shared.cs Method_8 returns it beside Method_9 (location at index). Sorts inside the GLOBAL_SETTINGS run."
}
```
