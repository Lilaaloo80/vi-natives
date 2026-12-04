---
ns: MISC
aliases: ["_GET_SOCIAL_POST_LIST", "_GET_ASSOCIATED_SOCIAL_POSTS"]
confidence: rage.tools estimate low
---
## _GET_ASSOCIATED_SOCIAL_MEDIA_POSTS

```c
// 0x205E220513E8BBD1
Entity _GET_ASSOCIATED_SOCIAL_MEDIA_POSTS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD2E50",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: (hash) -> span {ptr,count,stride 4} from index 0x1492dfb90+0x50 of the social media singleton; gamemodes iterates the u32 members and compares them with literal hashes. Sibling of 0xB7C4/0x6CE2; element kind guessed."
}
```
