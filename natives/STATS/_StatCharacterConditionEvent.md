---
ns: STATS
confidence: rage.tools exe-ghidra-medium
---
## _STAT_CHARACTER_CONDITION_EVENT

```c
// 0x021990947F4E56D6
void _STAT_CHARACTER_CONDITION_EVENT(int character, Hash condition);
```

## Parameters
* **character**:
* **condition**:

## Research
```json
{
 "rva": "0x04463490",
 "calls": 16,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts a two-int stats message (143336340, pool 0x148568a78, vtable 0x1463edca0); gamemodes calls it with a character and Hash(\"Hungry\")/Hash(\"Tired\")/0xC277344C per condition state"
}
```
