---
ns: MISC
confidence: rage.tools iter2-medium
---
## _PROCESS_GAME_MODE_REQUEST

```c
// 0x505C1435D0F8B556
int _PROCESS_GAME_MODE_REQUEST(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0FE80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Game mode manager 14aae3b70: 0/current hash keeps mode +0x40, else looks up and switches config (142afca30/142afcae0); steps request state +0x74/+0x7c and returns 0..3, which shared.cs switches on. Traps on defaultgamemode."
}
```
