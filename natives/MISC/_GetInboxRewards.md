---
ns: MISC
aliases: ["_GET_IDS_OF_REGISTERED_HASHES", "_GET_ID_RECORD_LIST"]
confidence: rage.tools estimate low
---
## _GET_INBOX_REWARDS

```c
// 0x3CE405F3E671A847
void _GET_INBOX_REWARDS(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C0AEB0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: appends each 0x90-byte record of game mode mgr 0x14aae3b70 (+0x24 count) as 14-cell struct; same records _IS_THIS_GAME_MODE_REWARD_AVAILABLE scans, each led by a Guid like SC inbox msgs; sorts HeldItemUses..IndexOfEntityBone."
}
```
