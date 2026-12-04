---
ns: MISC
aliases: ["_GET_NUM_SOCIAL_FEEDS"]
confidence: rage.tools iter2-medium
---
## _GET_NUM_SOCIAL_MEDIA_ACCOUNTS

```c
// 0x2C36CA707D7F4C8F
int _GET_NUM_SOCIAL_MEDIA_ACCOUNTS();
```

## Return value

## Research
```json
{
 "rva": "0x03CD2850",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns *(social media singleton 0x1492dfb90) or 0; shared.cs sizes new SocialMediaAccountSaveData[n] with it beside 0xE03A sizing SocialMediaPostSaveData[]. Window GET_MILLISECONDS_PER_GAME_MINUTE..GET_PACKED_STAT_BOOL_CODE."
}
```
