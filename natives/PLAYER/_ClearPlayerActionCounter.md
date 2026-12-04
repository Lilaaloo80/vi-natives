---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_ACTION_STATE"]
confidence: rage.tools estimate low
---
## _CLEAR_PLAYER_ACTION_COUNTER

```c
// 0xEE562930C77C6B6D
void _CLEAR_PLAYER_ACTION_COUNTER();
```

## Research
```json
{
 "rva": "0x044FD7C0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: finds component 0x047008ED in action library 0x14a9b3e18 and zeroes the u16 at +0x981 (maybe two byte flags). Called on cleanup after resetting 8 wheel items; _CLEAR_PLAYER_ACTION_FLAGS (0xFCD4) is used instead for the other two components."
}
```
