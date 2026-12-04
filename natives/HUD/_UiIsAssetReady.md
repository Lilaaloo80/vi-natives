---
ns: HUD
aliases: ["_IS_UI_VIDEO_PLAYING", "_IS_UI_ASSET_READY"]
confidence: rage.tools iter1-medium
---
## _UI_IS_ASSET_READY

```c
// 0x908357481A817D45
BOOL _UI_IS_ASSET_READY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CC450",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x044CC450->FUN_1444d1630 looks up assetHash in UI asset manager 1422d3380 (shared with load 0x1F7F and _UI_ASSET_RELEASE 0xD4B7), returning true via FUN_1455347f0 or entry+0x1c4==9; gamemodes.cs polls after 0x1F7F before notifying UI field; sits in UI_IS_* block."
}
```
