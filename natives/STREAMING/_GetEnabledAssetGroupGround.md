---
ns: STREAMING
aliases: ["_GET_ENABLED_GAMEPLAY_FEATURE_C"]
confidence: rage.tools estimate low
---
## _GET_ENABLED_ASSET_GROUP_GROUND

```c
// 0xD095E8D9E0EB8FBE
BOOL _GET_ENABLED_ASSET_GROUP_GROUND();
```

## Return value

## Research
```json
{
 "rva": "0x0445DD90",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: same registry 0x14a02d008 test for requester id [1478b27e8]; getter of _SET_ASSET_GROUP_GROUND_ENABLED (tag 0x3E48D700). gamemodes stores it as mask bit 4."
}
```
