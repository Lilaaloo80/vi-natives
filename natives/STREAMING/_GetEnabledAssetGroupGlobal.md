---
ns: STREAMING
aliases: ["_GET_ENABLED_GAMEPLAY_FEATURE_B"]
confidence: rage.tools estimate low
---
## _GET_ENABLED_ASSET_GROUP_GLOBAL

```c
// 0x6803B06A9E424E19
BOOL _GET_ENABLED_ASSET_GROUP_GLOBAL();
```

## Return value

## Research
```json
{
 "rva": "0x0445DD40",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: same registry 0x14a02d008 test for requester id [1478b27d8]; getter of _SET_ASSET_GROUP_GLOBAL_ENABLED (tag 0xA9FEE6FC). gamemodes stores it as mask bit 1. Getter order e0,d8,e8 matches setter order."
}
```
