---
ns: PLAYER
aliases: ["_GET_LOCAL_PLAYER_IS_USING_ACTION"]
confidence: rage.tools estimate low
---
## _GET_LOCAL_PLAYER_INTERACTION_ACTIVE

```c
// 0xDFE5F354C7FB0E05
BOOL _GET_LOCAL_PLAYER_INTERACTION_ACTIVE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFD20",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: true when the hash is in action library 0x14a9b3e18 list +0xE94/+0xE98 or a live pool entry (+0x24 == hash); scripts gate weapon/anim behaviour on 0xE7298C29. Sits between InputForInteraction and InteractionTypeInMask"
}
```
