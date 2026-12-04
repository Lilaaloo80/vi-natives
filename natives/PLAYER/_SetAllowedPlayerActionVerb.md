---
ns: PLAYER
aliases: ["_SET_ALLOW_PLAYER_ACTION_VERB"]
confidence: rage.tools estimate low
---
## _SET_ALLOWED_PLAYER_ACTION_VERB

```c
// 0xF4450B5400C2BB2D
void _SET_ALLOWED_PLAYER_ACTION_VERB(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505F60",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: inserts the hash into interaction library 0x14A9B3E18 set +0x7C98 (byte +4 = 1) if absent; exact inverse of 0x110A _CLEAR_ALLOWED_PLAYER_ACTION_VERB. Hashes are interaction option verbs (0x86466347 also goes to _ADD_INTERACTION_OPTION). Effect unread."
}
```
