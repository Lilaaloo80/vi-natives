---
ns: PED
aliases: ["_GET_NUM_ACTIVE_ENTRY_COUNT_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _GET_NUM_ACTIVE_BULLETS_FOR_PED

```c
// 0x44A2FA4AF7437839
int _GET_NUM_ACTIVE_BULLETS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84C10",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same bullet-table walk as 4809 but sums +0x1f0, the per-record count of bullet positions (+0x170 array) that IS_BULLET_IN_SCRIPT_AREA tests. Scripts test > 0 for the player in a volume. Sorts after 4809, before GET_NUM_AVAILABLE_*."
}
```
