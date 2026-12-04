---
ns: PLAYER
aliases: ["_GET_LOCAL_PLAYER_INTERACTION_PROGRESS", "_GET_LOCAL_PLAYER_HELD_INTERACTION_PROGRESS"]
confidence: rage.tools iter2-medium
---
## _GET_LOCAL_PLAYER_HOLD_INTERACTION_PROGRESS

```c
// 0x78981250A8645F75
float _GET_LOCAL_PLAYER_HOLD_INTERACTION_PROGRESS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFBA0",
 "calls": 236,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "CPlayerAction (0xD5CBB7E8) of kind 3: +0x5F8 if override +0x5FC set, else hold component 0xD4472091 +0x14, -1 otherwise; the kind-3 half of _GET_PLAYER_HOLD_PROGRESS. 234 sites test <= 0. Sorts GamepadAimState < x < IgnoredBy."
}
```
