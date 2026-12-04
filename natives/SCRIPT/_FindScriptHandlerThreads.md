---
ns: SCRIPT
aliases: ["_FIND_SCRIPT_EVENT_HANDLER_THREADS"]
confidence: rage.tools exe-ghidra-medium
---
## _FIND_SCRIPT_HANDLER_THREADS

```c
// 0xDC6C6D4CFDF3DA2C
void _FIND_SCRIPT_HANDLER_THREADS(int p0, int p1, Entity p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044FEA20",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "FUN_1416b7710 looks the first key up in hash map DAT_147bc4e40/48, then the second key, and fills a script array plus count with thread ids; shared.cs then checks IS_THREAD_ACTIVE on each; sits before _FIND_SCRIPT_HANDLER_WITH_CALLBACK"
}
```
