---
ns: MISC
aliases: ["_GET_NUM_SOCIAL_POSTS"]
confidence: rage.tools r1-high
---
## _GET_NUM_SOCIAL_MEDIA_POSTS

```c
// 0xE03A741D5FC683BB
int _GET_NUM_SOCIAL_MEDIA_POSTS();
```

## Return value

## Research
```json
{
 "rva": "0x03CD28A0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns social media singleton 0x1492dfb90 +0x24, the count of the post table _GET_SOCIAL_MEDIA_POST_DATA reads; sizes SocialMediaPostSaveData[]. Noun aligned with sibling _GET_NUM_SOCIAL_MEDIA_ACCOUNTS; still sorts after it and before GET_PACKED_STAT."
}
```
