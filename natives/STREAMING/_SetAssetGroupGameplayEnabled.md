---
ns: STREAMING
aliases: ["_SET_GAME_PAUSES_FOR_STREAMING"]
confidence: rage.tools estimate low
---
## _SET_ASSET_GROUP_GAMEPLAY_ENABLED

```c
// 0x576D3C5F2CD8CAE0
void _SET_ASSET_GROUP_GAMEPLAY_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04462080",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: requester [1478b27e0] adds tag 0xDB437AC6 to refcount registry 0x14a02d008 (resolving its id on first use) or drops its entry and refcount; no-op when already in that state. gamemodes drives it from mask bit 2. Noun guessed."
}
```
