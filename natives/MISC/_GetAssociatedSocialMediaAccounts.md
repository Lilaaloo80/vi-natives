---
ns: MISC
aliases: ["_GET_SOCIAL_FEED_LIST", "_GET_ASSOCIATED_SOCIAL_FEEDS"]
confidence: rage.tools iter2-medium
---
## _GET_ASSOCIATED_SOCIAL_MEDIA_ACCOUNTS

```c
// 0xB7C49838D170D6A7
Entity _GET_ASSOCIATED_SOCIAL_MEDIA_ACCOUNTS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD2DF0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "(hash) -> span {ptr,count,stride 8} from index 0x1492dfb90+0x68; gamemodes iterates it and resolves each element with 0xCF39 (account record). Subblock after GET_POSIX_TIME, before GET_FINAL_RENDERED_CAM_COORD; first of three lists."
}
```
