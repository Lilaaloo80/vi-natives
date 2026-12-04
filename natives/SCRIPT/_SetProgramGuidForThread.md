---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _SET_PROGRAM_GUID_FOR_THREAD

```c
// 0x2387008DF9672C78
void _SET_PROGRAM_GUID_FOR_THREAD(int p0, Entity p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03E912E0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves thread id; unless thread state +0x344 is 4..7 latches (+0x398) the 16-byte guid at +0x410 and int at +0x420, then notifies manager 0x14a922f78. gamemodes calls it before _SETUP_SCRIPT_THREAD_GUID_ACTIVE."
}
```
