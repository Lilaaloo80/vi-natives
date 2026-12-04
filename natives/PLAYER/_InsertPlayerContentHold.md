---
ns: PLAYER
aliases: ["_INHIBIT_PLAYER_WEAPON_SWAP", "_INVOKE_PLAYER_COMMAND_BY_HASH"]
confidence: rage.tools iter1-medium
---
## _INSERT_PLAYER_CONTENT_HOLD

```c
// 0x4541F51EECC19AE1
void _INSERT_PLAYER_CONTENT_HOLD(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04502A20",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04502A20->FUN_144515d60: calls FUN_141dc53d0(DAT_14a9ec928, 6, hash, {}, 0) inserting per-thread hash hold into category 6; remover twin is 0x1F8E421B2B0BE4E2 (FUN_141dc5300); scripts pass com_sfh_fltpk/ie_sexrb in tutorials. Not jump suppression."
}
```
