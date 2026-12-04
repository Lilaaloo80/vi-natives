---
ns: STREAMING
aliases: ["_SET_GLOBAL_LOD_STREAMING_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_ASSET_GROUP_GLOBAL_ENABLED

```c
// 0xC23D59A3EE379366
void _SET_ASSET_GROUP_GLOBAL_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044620D0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: same toggle as _SET_ASSET_GROUP_GAMEPLAY_ENABLED for requester [1478b27d8], tag 0xA9FEE6FC; gamemodes passes (blocker mask == 0) whenever the mask changes. Three requester ids created together in 141e3d620."
}
```
