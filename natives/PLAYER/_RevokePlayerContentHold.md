---
ns: PLAYER
aliases: ["_SCRIPT_RELEASE_PLAYER_SYSTEM_HOLD", "_REVERT_PLAYER_CONTENT_SET"]
confidence: rage.tools iter2-medium
---
## _REVOKE_PLAYER_CONTENT_HOLD

```c
// 0x1F8E421B2B0BE4E2
void _REVOKE_PLAYER_CONTENT_HOLD(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505EC0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes the caller's (hash) hold from category 6 of hold table 0x14a9ec928 (141dc5300); _INSERT_PLAYER_CONTENT_HOLD adds category 6. Scripts pass com_sfh_fltpk/ie_sexrb in cleanup. Sorts _RESTORE_PLAYER_STATE_HASH < x < _SET_AI_*, so not REMOVE/RELEASE."
}
```
