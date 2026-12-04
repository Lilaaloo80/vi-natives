---
ns: MISC
aliases: ["_GET_NEXT_SOCIAL_POST_TO_DELIVER"]
confidence: rage.tools r2-medium
---
## _GET_NEXT_SOCIAL_MEDIA_POST_TO_DELIVER

```c
// 0xA536E843692D1ABF
int _GET_NEXT_SOCIAL_MEDIA_POST_TO_DELIVER(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD2730",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Takes {ptr,count} span, resumes cursor over social media singleton 0x1492dfb90 groups, returns next undelivered post hash or -1. Noun aligned with _GET_NUM_SOCIAL_MEDIA_POSTS; NextNewsItem<x<NumContent still holds."
}
```
