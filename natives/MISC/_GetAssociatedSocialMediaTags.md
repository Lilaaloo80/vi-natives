---
ns: MISC
aliases: ["GET_SCRIPTED_CAM_DIRECTION", "_GET_ASSOCIATED_SOCIAL_TAGS"]
confidence: rage.tools estimate low
---
## _GET_ASSOCIATED_SOCIAL_MEDIA_TAGS

```c
// 0x6CE28DBD0B767812
Entity _GET_ASSOCIATED_SOCIAL_MEDIA_TAGS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD2EB0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: (hash) -> span {ptr,count,stride 4} from index 0x1492dfb90+0x38; only a native.cs wrapper beside the 0x205E/0xB7C4 wrappers. Third list of the social media singleton; element kind a guess, order fixed after 0x205E."
}
```
