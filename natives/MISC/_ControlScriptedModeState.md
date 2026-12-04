---
ns: MISC
confidence: rage.tools estimate low
---
## _CONTROL_SCRIPTED_MODE_STATE

```c
// 0x2BA2D5BE6349EA8C
void _CONTROL_SCRIPTED_MODE_STATE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C068F0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: double-buffered record 0x149099de0+idx*0x130: active byte +0x10, mode +0x14, clears +0x20..+0x50 and +0x110; false resets (1439d0860) and stores -1. One UI script calls (1,1) at mission HUD init, (1,0) at teardown, (0,1)/(0,0) elsewhere."
}
```
