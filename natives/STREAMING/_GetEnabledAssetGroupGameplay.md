---
ns: STREAMING
aliases: ["_GET_ENABLED_GAMEPLAY_FEATURE_A"]
confidence: rage.tools estimate low
---
## _GET_ENABLED_ASSET_GROUP_GAMEPLAY

```c
// 0xF4F166391FF105CB
BOOL _GET_ENABLED_ASSET_GROUP_GAMEPLAY();
```

## Return value

## Research
```json
{
 "rva": "0x0445DCF0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: true when requester id [1478b27e0] has an entry in the locked 0xc-stride list of refcount registry 0x14a02d008; getter of _SET_ASSET_GROUP_GAMEPLAY_ENABLED (tag 0xDB437AC6). gamemodes stores it as mask bit 2. Noun shared with setter, guessed."
}
```
