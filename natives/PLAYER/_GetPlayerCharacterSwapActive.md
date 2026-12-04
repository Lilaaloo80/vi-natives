---
ns: PLAYER
aliases: ["_GET_PLAYER_CHARACTER_IS_SWITCHING", "_GET_PLAYER_CONTROL_ENABLED"]
confidence: rage.tools estimate low
---
## _GET_PLAYER_CHARACTER_SWAP_ACTIVE

```c
// 0xDDDB538E4C474272
BOOL _GET_PLAYER_CHARACTER_SWAP_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x03E86CF0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns byte 0x1498f84a8, the flag A57D sets 1 right after _CHANGE_PLAYER_TO_PED to a tagged ped and 0 after _CLEAR_PLAYER_CHARACTER_STATE_REQUEST; helicopterhunt waits on it with IS_SCREEN_FADING_IN. Sorts GET_PERSCHAR_FROM..<x<GET_PLAYER_DISMOUNT."
}
```
