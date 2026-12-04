---
ns: MISC
aliases: ["_0xA5DA8EB6B033F543"]
confidence: rage.tools iter2-medium
---
## _CLEAR_GLOBAL_SCRIPT_SET

```c
// 0xA5DA8EB6B033F543
void _CLEAR_GLOBAL_SCRIPT_SET(int index);
```

## Parameters
* **index**:

## Research
```json
{
 "rva": "0x044FEC60",
 "calls": 0,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "If the calling script thread is valid, empties hash set 0x14a9ec928[index] (control bytes 0x80) and releases its elements; global twin of _CLEAR_PLAYER_SCRIPT_SET (player, index) at the next handler. Opens the sub-block before GET_CGOFFSET."
}
```
