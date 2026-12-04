---
ns: MISC
aliases: ["_GET_NUM_DATA_GROUPS"]
confidence: rage.tools iter2-medium
---
## _GET_NUM_LOCATION_TRAITS

```c
// 0x62AEE2205EAFFC15
int _GET_NUM_LOCATION_TRAITS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500860",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Location map *0x149e25720 by id, returns u16 count at entry +0x20 (0 if absent); shared Method_17 loops _TRY_GET_LOCATION_TRAIT_AT_INDEX(id,i) i < this into an int set. Twin of 0x452D; after _GET_NUM_LOCATION_LINKS_TO."
}
```
