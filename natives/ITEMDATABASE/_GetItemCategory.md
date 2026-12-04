---
ns: ITEMDATABASE
confidence: rage.tools estimate low
---
## _GET_ITEM_CATEGORY

```c
// 0x84DF289BC5755C43
Hash _GET_ITEM_CATEGORY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83C50",
 "calls": 50,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: item database 14ab83eb8 lookup (shared with ammo natives), loaded (+0x19) -> def+0x10 -> +0x10, else -1; 50 calls, a mission compares the livery slot item's value with 0x64A02C1A. Window GetIsWaypointRecordingLoaded..GetItemParentKey."
}
```
