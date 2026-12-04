---
ns: MISC
aliases: ["_GET_SOCIAL_MEDIA_DATA_VERSION"]
confidence: rage.tools r2-medium
---
## _GET_SOCIAL_MEDIA_POST_DATA_VERSION

```c
// 0xC632EEABCBB403C9
int _GET_SOCIAL_MEDIA_POST_DATA_VERSION();
```

## Return value

## Research
```json
{
 "rva": "0x03CD32D0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns dword +4 of social media singleton 0x1492dfb90; scripts rebuild SocialMediaPostSaveData[] on change. SocialPost sorted after next _GET_SOCIAL_MEDIA_POST_DATA; MEDIA form sorts AccountData<x<PostData, like TEXT_MESSAGE pair."
}
```
