---
ns: PLAYER
aliases: ["_0xBDC33D7F6BA9DD3A", "_CLEAR_PLAYER_SCRIPT_SET"]
confidence: rage.tools estimate low
---
## _CLEAR_PLAYER_CHARACTER_STATE_REQUEST_SLOT

```c
// 0xBDC33D7F6BA9DD3A
void _CLEAR_PLAYER_CHARACTER_STATE_REQUEST_SLOT(int player, int index);
```

## Parameters
* **player**:
* **index**:

## Research
```json
{
 "rva": "0x044FECB0",
 "calls": 0,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if the script handler is valid, finds the character record (map 0x14A94B7A8 +0x150, stride 0x170, as 0x7BAA/0xCCFB) and empties request slot +0x18+slot*0x10 wholesale; no script calls. Global twin 0xA5DA."
}
```
