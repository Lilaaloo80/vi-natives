---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _GET_PLAYER_HOLD_PROGRESS

```c
// 0xBF38FE57EEE3BFBE
float _GET_PLAYER_HOLD_PROGRESS(int action);
```

## Parameters
* **action**:

## Return value

## Research
```json
{
 "rva": "0x04501100",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "resolves an action object (class 0xd5cbb7e8), type +0x28 3 or 6: returns override +0x5f8 or the hold component progress +0x14, else -1.0; scripts compare < 1.0 / == 0.0 and scale effects by it; sits after _GET_PLAYER_HOLD_NAMED_INPUT_PROGRESS"
}
```
