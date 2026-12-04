---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _IS_PLAYER_TRANSIENT_FLAG_SET

```c
// 0x61A08CBC8E835091
BOOL _IS_PLAYER_TRANSIENT_FLAG_SET(int player, int flag);
```

## Parameters
* **player**:
* **flag**:

## Return value

## Research
```json
{
 "rva": "0x04503500",
 "calls": 33,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "player ped -> player-info component (FUN_144da6540) +0x1080 bitset at +0x18, returns bit (flag & 31) of word flag>>5; scripts query flags 8, 9, 22, 59 with GET_PLAYER_INDEX"
}
```
