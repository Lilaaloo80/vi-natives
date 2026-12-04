---
ns: MISC
aliases: ["_SET_POI_GROUP_TAG_BIT"]
confidence: rage.tools iter1-medium
---
## _SET_TAG_BIT_OF_LOCATION_GROUP

```c
// 0x627AE424B521075B
void _SET_TAG_BIT_OF_LOCATION_GROUP(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8A50",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03CD8A50->0x143cdc780 looks up groupHash in 0x149e25080 via 0x14060bf10 and sets bit tagBit in +0x68; exact set-twin of MISC::_CLEAR_TAG_BIT_OF_LOCATION_GROUP (0xB2BE85D00ECEEAB4, gamemodes.cs:50896 if/else on 0xD7AA9C01,14). Sorts after SetStateFlag.. before SetUnavailable.."
}
```
