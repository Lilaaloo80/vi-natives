---
ns: PLAYER
confidence: rage.tools iter2-medium
---
## _SET_PLAYER_ACTION_NO_LONGER_NEEDED

```c
// 0xF4E59044312A85F6
void _SET_PLAYER_ACTION_NO_LONGER_NEEDED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045072B0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "One-way: sets byte +0x94c=1 on the class-0xD5CBB7E8 action. Scripts call it when a minigame interaction finishes, after IS_PLAYER_CONTROL_ON on the handle. Between LABEL_FOR_HASH and PAUSED."
}
```
