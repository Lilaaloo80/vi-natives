---
ns: MISC
aliases: ["_GET_NUM_DATA_ENTRIES_IN_GROUP", "_GET_NUM_LOCATION_LINK_IDS"]
confidence: rage.tools iter1-medium
---
## _GET_NUM_LOCATION_LINKS_FROM

```c
// 0x9385820775FF5704
int _GET_NUM_LOCATION_LINKS_FROM(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04500740",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "1445175b0 looks up (locationId,linkType) in location graph 0x149e25720 (1456b3cf0 + bsearch) returning first link-array count (+4); shared.cs:1113821 bounds 0x45E7 (_TRY_GET_LOCATION_LINK_AT_INDEX). Not GET_NAME_OF_ZONE; sorts before 0xE074."
}
```
