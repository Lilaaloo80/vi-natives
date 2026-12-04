---
ns: PERSCHAR
confidence: rage.tools exe-ghidra-medium
---
## _SAVEGAME_AWAIT_PERSCHAR

```c
// 0xB776F68AB1521E6B
Any _SAVEGAME_AWAIT_PERSCHAR(int characterHash, int timeoutMs, Any cancellationToken, int callerLine);
```

## Parameters
* **characterHash**:
* **timeoutMs**:
* **cancellationToken**:
* **callerLine**:

## Return value

## Research
```json
{
 "rva": "0x04461C60",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Async Task native: queues a waiter with a timeout (param + game time) completed when the perschar record of the hash is flagged loaded (the +0x28 byte 0x81AE reads); scripts await it with 5000 ms after repositioning a perschar ped"
}
```
