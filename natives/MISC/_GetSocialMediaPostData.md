---
ns: MISC
aliases: ["_GET_TABLE_DATA_RECORD", "_GET_SOCIAL_POST_DATA"]
confidence: rage.tools iter2-medium
---
## _GET_SOCIAL_MEDIA_POST_DATA

```c
// 0x94072A1041DC457F
Any* _GET_SOCIAL_MEDIA_POST_DATA(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD3320",
 "calls": 43,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(hash,&found) -> 10-cell record from the SwissTable 0x1492dfb90+0x20/+0x28 (0x60-byte entries) whose count 0xE03A returns to size SocialMediaPostSaveData[]; default 0x1492dfed0; scripts then read 0xCF39 with f_4. After _GET_SOCIAL_MEDIA_DATA_VERSION."
}
```
