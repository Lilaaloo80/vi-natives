---
ns: MISC
aliases: ["_IS_GAMEPLAY_HASH_ENABLED", "_IS_IPL_ACTIVE_BY_HASH"]
confidence: rage.tools iter1-medium
---
## _IS_GAME_MODE_CONFIG_FLAG_SET

```c
// 0x81CFD7C096D67A69
BOOL _IS_GAME_MODE_CONFIG_FLAG_SET(Hash iplHash);
```

## Parameters
* **iplHash**:

## Return value

## Research
```json
{
 "rva": "0x03C0EC10",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03C0EC10->0x03C2BB70: looks up hash in game-mode manager 0x14aae3b70+0x30/+0x38 (same map as _PROCESS_GAME_MODE_REQUEST), fills config via 0x141b6bb40, returns bool +0x48; shared.cs guards SET_ALL_MAPDATA_CULLED. Not IS_IPL_ACTIVE_BY_HASH (IPLs at 0x0446xxxx)."
}
```
