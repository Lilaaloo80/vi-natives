---
ns: MISC
aliases: ["_GET_SHARED_DATA_RECORD", "_GET_SOCIAL_FEED_DATA"]
confidence: rage.tools iter2-medium
---
## _GET_SOCIAL_MEDIA_ACCOUNT_DATA

```c
// 0xCF39A624A3C86232
Any* _GET_SOCIAL_MEDIA_ACCOUNT_DATA(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD3270",
 "calls": 23,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(hash,&found) -> 7-cell record from sorted 0x40-byte entries at 0x1492dfb90+0x10, default 0x1492dfe98; keys come from 0xB7C4 lists and from field f_4 (owner) of 0x9407 post records. Sorts before _GET_SOCIAL_MEDIA_DATA_VERSION."
}
```
